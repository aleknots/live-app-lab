# Live App Kubernetes Lab

[![YAML Lint & Syntax Validation](https://github.com/aleknots/live-app-lab/actions/workflows/yaml-lint.yml/badge.svg?branch=main)](https://github.com/aleknots/live-app-lab/actions/workflows/yaml-lint.yml)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.28%2B-326CE5?logo=kubernetes&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-10-003545?logo=mariadb&logoColor=white)
![Kustomize](https://img.shields.io/badge/Kustomize-GitOps-326CE5?logo=kubernetes&logoColor=white)
![Licença](https://img.shields.io/badge/License-MIT-green.svg)

Lab completo de implantação no Kubernetes para a aplicação **Live** e banco de dados **MariaDB**, contando com armazenamento persistente, gerenciamento dinâmico de secrets e integração com Kustomize (Kind / Minikube / AKS).

---

## 📁 Estrutura do Lab

```text
live-app-lab/
├── 00-namespace.yaml        # Cria o namespace live-lab
├── 01-secrets-example.yaml  # Secrets com credenciais padrão do MariaDB
├── 02-pvc.yaml              # Volumes PVC para MariaDB (4Gi) e Dados do Live (10Gi)
├── 04-deployment.yaml       # Deployment com containers MariaDB 10 e Live (aleknots/live:4.0.18)
├── 05-service.yaml          # Serviço NodePort (porta 8080 / NodePort 30080)
├── 06-ingress.yaml          # Ingress para acesso via host (live.lab.local)
├── kustomization.yaml       # Manifesto Kustomize raiz (gera dinamicamente o ConfigMap da licença)
├── license.lic              # Arquivo local de licença (ignorado pelo git)
└── .gitignore               # Ignora arquivos sensíveis de licença (*.lic)
```

---

## 🔒 Gerenciamento de Licenças (DevSecOps)

Para evitar expor arquivos de licença em repositórios Git públicos:
- O arquivo `license.lic` permanece no diretório raiz e está listado no `.gitignore`.
- O Kustomize (`kustomization.yaml`) utiliza `configMapGenerator` para ler o `license.lic` local e gerar automaticamente o `ConfigMap/live-license-default` no cluster durante o `kubectl apply -k .`.

---

## ✅ Pré-requisitos

- Um cluster Kubernetes com StorageClass `standard` (kind e minikube já têm) e, para o Ingress, o ingress-nginx.
- A imagem `aleknots/live:4.0.18` acessível pelo cluster. Ela **não está pública** no Docker Hub: faça `docker login` com a conta que tem acesso e crie um `imagePullSecret`, ou carregue a imagem no kind (`kind load docker-image aleknots/live:4.0.18`).
- O arquivo `license.lic` do Live na raiz desta pasta. Sem ele o `kubectl apply -k .` falha com `license.lic: no such file or directory`.
- Senhas do MariaDB: o `01-secrets-example.yaml` traz senhas de lab (`rootpassword123` e `dbpassword123`). Troque antes de usar fora do notebook.

## 🚀 Guia de Implantação (Kind / Minikube)

### 1. Aplicar todos os recursos via Kustomize:

```bash
kubectl apply -k .
```

### 2. Monitorar a criação dos Pods:

```bash
kubectl get pods -n live-lab -w
```

### 3. Acessar a Aplicação:

#### Opção A: Via Port-Forward
```bash
kubectl -n live-lab port-forward svc/live-service 8080:8080
```
Acesse no navegador: `http://localhost:8080`

#### Opção B: Via NodePort (Kind)
Acesse no navegador: `http://localhost:30080`

---

## 🧹 Removendo o Lab

```bash
kubectl delete -k .
```

## Validação (01/12/2026)

Com um `license.lic` fictício, o `kubectl kustomize .` gera 9 recursos e todos passam no `kubeconform`. O lab não foi executado: precisa da licença e da imagem do Live, que não são públicas.
