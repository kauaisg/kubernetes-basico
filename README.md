# Kubernetes Básico - Live FIAP

Este repositório contém **manifestos de exemplo** para uma live sobre Kubernetes básico, demonstrando os principais tipos de objetos e um **stack completo** (aplicação + banco de dados + ingress) executando localmente via **kind**.

---

## Estrutura do repositório

```
.
├── README.md
├── kind/
│   └── kind-config.yaml            # Configuração do cluster kind (com portas mapeadas para Ingress)
├── examples/                       # Exemplos de TODOS os principais objetos do Kubernetes
│   ├── 01-namespace.yaml
│   ├── 02-pod.yaml
│   ├── 03-replicaset.yaml
│   ├── 04-deployment.yaml
│   ├── 05-service-clusterip.yaml
│   ├── 06-service-nodeport.yaml
│   ├── 07-service-loadbalancer.yaml
│   ├── 08-configmap.yaml
│   ├── 09-secret.yaml
│   ├── 10-persistentvolume.yaml
│   ├── 11-persistentvolumeclaim.yaml
│   ├── 12-statefulset.yaml
│   ├── 13-daemonset.yaml
│   ├── 14-job.yaml
│   ├── 15-cronjob.yaml
│   ├── 16-ingress.yaml
│   ├── 17-hpa.yaml
│   ├── 18-resourcequota.yaml
│   ├── 19-limitrange.yaml
│   ├── 20-networkpolicy.yaml
│   ├── 21-serviceaccount-rbac.yaml
│   └── 22-probes.yaml
└── app-stack/                      # Aplicação completa: API + Postgres + Ingress
    ├── 00-namespace.yaml
    ├── 01-configmap.yaml
    ├── 02-secret.yaml
    ├── 03-postgres-pvc.yaml
    ├── 04-postgres-statefulset.yaml
    ├── 05-postgres-service.yaml
    ├── 06-app-deployment.yaml
    ├── 07-app-service.yaml
    └── 08-app-ingress.yaml
```

---

## Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/)
- [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- (Opcional) [k9s](https://k9scli.io/) para visualizar o cluster

### Instalação rápida

#### macOS

```bash
brew install --cask docker
brew install kind kubectl k9s
```

Abra o Docker Desktop antes de criar o cluster.

#### Ubuntu

```bash
sudo apt-get update
sudo apt-get install -y docker.io curl
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
newgrp docker

ARCH="$(dpkg --print-architecture)"
curl -Lo ./kind "https://kind.sigs.k8s.io/dl/v0.31.0/kind-linux-${ARCH}"
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind

curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/${ARCH}/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl

# Opcional
sudo snap install k9s
```

Se o Docker ainda pedir permissão após o `usermod`, feche e abra o terminal novamente.

#### Windows PowerShell

Execute em um PowerShell como Administrador:

```powershell
winget install -e --id Docker.DockerDesktop
winget install -e --id Kubernetes.kind
winget install -e --id Kubernetes.kubectl
winget install -e --id Derailed.k9s
```

Abra o Docker Desktop antes de criar o cluster.

---

## Subindo o cluster kind

O cluster usa **1 control-plane + 2 workers** e expõe as portas 80/443 para acessarmos o **Ingress** direto pelo `localhost`.

Execute os comandos abaixo na raiz do repositório:

```bash
kind create cluster --name k8s-live --config kind/kind-config.yaml
kubectl cluster-info --context kind-k8s-live
kubectl get nodes
```

### Instalando o Ingress Controller (NGINX)

```bash
kubectl apply -f https://kind.sigs.k8s.io/examples/ingress/deploy-ingress-nginx.yaml

# Garantir que o controller rode no node que expõe as portas 80/443 no kind
kubectl patch deployment ingress-nginx-controller -n ingress-nginx --type=merge -p '{"spec":{"template":{"spec":{"nodeSelector":{"ingress-ready":"true"}}}}}'

# Aguardar o ingress ficar pronto
kubectl wait --namespace ingress-nginx --for=condition=ready pod --selector=app.kubernetes.io/component=controller --timeout=180s
```

### (Opcional) Instalar o metrics-server (para HPA funcionar no kind)

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch -n kube-system deployment metrics-server --type=json -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

---

## Exemplos individuais

Aplique e demonstre cada objeto, na ordem:

```bash
kubectl apply -f examples/01-namespace.yaml
kubectl apply -f examples/02-pod.yaml
# ... e assim por diante
```

Ou aplique tudo de uma vez:

```bash
kubectl apply -f examples/
```

### Comandos para demonstrar

```bash
kubectl get all -n demo
kubectl describe pod nginx-pod -n demo
kubectl logs nginx-pod -n demo
kubectl exec -it nginx-pod -n demo -- sh
kubectl scale deployment nginx-deployment --replicas=5 -n demo
kubectl rollout status deployment nginx-deployment -n demo
kubectl rollout undo deployment nginx-deployment -n demo
kubectl port-forward svc/nginx-clusterip 8080:80 -n demo
```

---

## Subindo o stack completo (App + Postgres + Ingress)

```bash
kubectl apply -f app-stack/
```

Aguarde os pods ficarem prontos:

```bash
kubectl get pods -n app-stack -w
```

### Acessando a aplicação

Como o `kind` foi configurado para mapear as portas 80/443 do host para o cluster, basta acessar via `localhost`.

```bash
curl http://localhost
```

Para usar o hostname configurado no Ingress, adicione `app.local` ao arquivo de hosts do sistema.

macOS e Ubuntu:

```bash
echo "127.0.0.1 app.local" | sudo tee -a /etc/hosts
```

Windows PowerShell como Administrador:

```powershell
Add-Content -Path "$env:SystemRoot\System32\drivers\etc\hosts" -Value "127.0.0.1 app.local"
```

Depois:

```bash
curl http://app.local
# ou abra no navegador: http://app.local
```

### Validando o banco de dados

```bash
kubectl exec -it -n app-stack postgres-0 -- psql -U appuser -d appdb -c "\dt"
```

---

## Limpando o ambiente

```bash
# Remover apenas os recursos
kubectl delete -f app-stack/
kubectl delete -f examples/

# Ou destruir o cluster inteiro
kind delete cluster --name k8s-live
```

---

## Mapa dos objetos demonstrados

| # | Objeto | Para que serve |
|---|--------|----------------|
| 1 | **Namespace** | Isolamento lógico de recursos |
| 2 | **Pod** | Menor unidade executável |
| 3 | **ReplicaSet** | Garante N réplicas de um Pod |
| 4 | **Deployment** | Gerencia ReplicaSets (rollout/rollback) |
| 5-7 | **Service** (ClusterIP/NodePort/LoadBalancer) | Expõe Pods na rede |
| 8 | **ConfigMap** | Configurações não sensíveis |
| 9 | **Secret** | Configurações sensíveis (senhas, tokens) |
| 10-11 | **PV / PVC** | Armazenamento persistente |
| 12 | **StatefulSet** | Workloads com estado (DBs) |
| 13 | **DaemonSet** | 1 Pod por nó (logs, métricas) |
| 14 | **Job** | Tarefa que roda até concluir |
| 15 | **CronJob** | Jobs agendados |
| 16 | **Ingress** | Roteamento HTTP/HTTPS externo |
| 17 | **HPA** | Auto-scaling baseado em métricas |
| 18-19 | **ResourceQuota / LimitRange** | Limites de uso por namespace |
| 20 | **NetworkPolicy** | Firewall entre Pods |
| 21 | **ServiceAccount + RBAC** | Identidade e permissões |
| 22 | **Probes** | Liveness / Readiness / Startup |

---

## Dicas para visualizar

- Use `kubectl explain <objeto>` para mostrar a documentação no terminal.
- Use `kubectl get <obj> -o yaml` para mostrar o YAML real aplicado.
- Use `--dry-run=client -o yaml` para gerar manifestos rapidinho:
  ```bash
  kubectl create deployment demo --image=nginx --dry-run=client -o yaml
  ```
- Demonstre rolling update trocando a imagem:
  ```bash
  kubectl set image deployment/nginx-deployment nginx=nginx:1.27 -n demo
  ```