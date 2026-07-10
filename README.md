# ☸️ Guess Game - Arquitetura Kubernetes (K3D)

**Nota:** *Este repositório é uma entrega acadêmica focada em orquestração avançada com Kubernetes. O código-fonte original da aplicação (Node.js/Python) não foi alterado. O projeto migrou a infraestrutura anterior de Docker Compose para manifestos K8s, cumprindo os requisitos de Persistência, Auto-Escala (HPA) e Isolamento de Serviços.*

---

## 🏗️ Descrição dos Componentes K8s (Design da Arquitetura)

Todos os manifestos de infraestrutura estão alocados de forma declarativa na pasta `/k8s` do repositório:

* **`db.yaml` (Banco de Dados Postgres):** Implementa um `Deployment` do Postgres 15 atrelado a um `PersistentVolumeClaim` (PVC) de 1Gi para garantir a persistência dos dados. Um `Service` ClusterIP foi configurado na porta 5432.
* **`backend.yaml` (API Flask & Auto-Escala):** O Deployment consome a imagem `lucasmatarelli/guess_game_backend:v1` diretamente do Docker Hub. Foram implementadas métricas de CPU e Memória para habilitar o `HorizontalPodAutoscaler` (HPA), mantendo de 3 a 10 replicas.
* **`frontend.yaml` (React):** Utiliza NGINX como servidor estático do React consumindo a imagem `lucasmatarelli/guess_game_frontend:v1`. Um `Service` expõe a porta 80.

---

## 🚀 Como instalar e rodar a aplicação (K3D)

**1. Clone o repositório:**
`git clone https://github.com/LucasMatarelli/guess-game-k8s.git`

**2. Aplique os manifestos do Kubernetes:**
Acesse a raiz do projeto e execute:
`kubectl apply -f k8s/`

**3. Aguarde o provisionamento (Status Running):**
`kubectl get pods -w`

**4. Libere o acesso ao Frontend (Port-Forward):**
`kubectl port-forward svc/frontend 3000:80`

🔥 **URL DE ACESSO:** A aplicação estará disponível no endereço: **http://localhost:3000**

---

## ✨ Jogo de Adivinhação com Flask (Projeto Original)

O jogador deve adivinhar uma senha criada aleatoriamente, e o sistema fornecerá feedback.
* Criação de novo jogo com senha do usuário.
* Senhas armazenadas em base64.
* Requisitos: Python 3.12, Node 18.17.0 e Banco local.

## 🕹️ Como Jogar

1. **Criar Jogo:** Acesse `http://localhost:3000`, digite uma frase secreta e salve o `game-id`.
2. **Adivinhar:** Vá para o endpoint breaker, entre com o `game_id` e tente adivinhar.
