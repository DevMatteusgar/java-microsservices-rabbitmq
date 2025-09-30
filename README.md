# Introdução

Aplicação full-stack com Spring Framework + Angular + PostgreSQL baseada na arquitetura de microsserviços utilizando menssageria com o broker RabbitMQ rodando em um cluster kubernetes em uma máquina Vagrant provisionada.

# 1.0 Stack de tecnologias

- Java Spring Framework (JPA, Security, JWT)
- PostgreSQL (DB Relacional)
- Menssageria AMQP com broker RabbitMQ
- Interfaces de usuário com Angular
- Cluster Kubernetes com Minikube
- Provisionamento de máquinas virtuais locais com Vagrant

# 2.0 Componentes

## 2.1 Backend: Microsserviços Java

### Gateway

- Roteamento para os microserviços
- Filtro de token JWT para validação de acesso aos microsserviços

### Auth-service

- Geração de token JWT
- Login/Register de usuários
- CRUD de usuários

### User-service

- Queries customizadas de usuários

### Product-service

- CRUD de produtos
- Métodos GET com @Request Params

## 2.2 Menssageria: RabbitMQ

- Utilizando persistência e sincronização de mensagens

### Auth-service → Publisher

- Events: User.created/User.updated/User.deleted

### User-service → Consumer de Auth-service

- exchange = users
- queue = users.queue.users
- ReadModelDb de UserModel

### Product-service → Consumer de Auth-service

- exchange = users
- queue = users.queue.products
- ReadModelDb de UserModel

## 2.3 Frontend: Angular

### Login-page

- Formulário de login

### Register-page

- Formulário de registro

### Product-page

- Formulário de registro de produto
- Tabela de produtos

## 2.4 Cluster: Kubernetes

### Namespace → java-microsservices

### Microsservices → Manifests

- Deployment
- Service
- ConfigMap
- Secret
- Pvc

### Microsservices → Monitoring

- Probes Liveness
- Probes Readiness

### Ingress Controller → Nginx server

- /Web → Para aplicação Angular
- /Auth → Para auth-service
- /User → Para user-service
- /Product → Para product-service

# 3.0 Deploy da aplicação

## 3.1 Iniciar a máquina virtual vagrant

`vagrant up` → subir a máquina virtual

`vagrant ssh` → conectar-se á máquina virtual

## 3.2 Acessar o diretório do projeto

`cd /vagrant/services` → dentro da vm após “vagrant ssh” acessar o diretório do projeto

## 3.3 Iniciar o cluster minikube

`chmod +X ./start-minikube` → define o script como executável (script inicializador do minikube)

`./start-minikube` → executa o script

## 3.4 Build das imagens

`eval $(minikube docker-env)` → utilizar o docker do minikube

`docker build -t angular-app:latest ./web-app/user-interface/`

`docker build -t gateway-service:latest ./gateway/`

`docker build -t auth-service:latest ./auth-service/`

`docker build -t user-service:latest ./user-service/`

`docker build -t product-service:latest ./product-service/`

## 3.5 Aplicar os manifests k8s

`kubectl apply -f ./kubernetes/rabbitmq/`

`kubectl apply -f ./kubernetes/gateway/`

`kubectl apply -f ./kubernetes/auth-service/`

`kubectl apply -f ./kubernetes/user-service/`

`kubectl apply -f ./kubernetes/product-service/`

`kubectl apply -f ./kubernetes/web-app/`

## 3.6 Verficar os serviços

`kubectl get deployments,pods,svc`

## 3.7 Configurar o ingress

`minikube addons enable ingress` → habilita o ingress no minikube

`minikube addons enable metrics-server`

`kubectl get svc -n ingress-nginx` → verifica se o ingress controller está rodando

`kubectl apply -f ./kubernetes/ingress/` → aplica o manifest do ingress customizado

`kubectl get ingress` → verifica o ingress customizado

## 3.8 Port-Foward no ingress controller

`kubectl port-forward --address 0.0.0.0 svc/ingress-nginx-controller 30080:80 -n ingress-nginx`

## 3.9 Acessar no navegador aplicação via ingress controller

http://192.168.56.12:30080/web/register → registro de usuário

http://192.168.56.12:30080/web/login → login de usuário

http://192.168.56.12:30080/web/products → página de produtos [Rota protegida por autenticação]

# 4.0 Diagramas back-end e front-end

## 4.1 Back-end

![Captura de tela do projeto](Diagrams/backend-diagram.jpg)

## 4.2 Front-end

![Captura de tela do projeto](Diagrams/frontend-diagram.png)
