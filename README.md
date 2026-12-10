# Site Pessoal NGINX no Kubernetes (Kind)

Projeto demonstrando a criação de uma imagem Docker personalizada baseada em **NGINX**, carregamento local em um cluster **Kubernetes (Kind)** e exposição via **Ingress Controller** utilizando domínio personalizado (`sergio.com.br/silva`).

## Estrutura de Arquivos

- `index.html`: Página estática exibindo o nome completo (**Sérgio Henrique da Silva**).
- `Dockerfile`: Receita de build baseada em `nginx:alpine` copiando a página para `/usr/share/nginx/html/`.
- `deploy-sergio.yaml`: Manifesto Kubernetes contendo `Deployment`, `Service` e `Ingress` com `rewrite-target: /`.

## Passo a Passo de Execução

### 1. Build da Imagem e Carga no Kind
```bash
docker build -t nginx-sergio:latest .
kind load docker-image nginx-sergio:latest --name cluster-sergio
```

### 2. Deploy no Kubernetes
```bash
kubectl apply -f deploy-sergio.yaml
kubectl get pods -n app-sergio -l app=site-sergio
```

### 3. Configuração de Rede Local (Debian)
```bash
echo "127.0.0.1 sergio.com.br" | sudo tee -a /etc/hosts
sudo iptables -t nat -A OUTPUT -p tcp -d 127.0.0.1 --dport 80 -j REDIRECT --to-ports 7080
```

## Acesso

Acesse no navegador: **`http://sergio.com.br/silva`**
