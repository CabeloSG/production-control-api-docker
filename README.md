# 🚀 ERP Production Control

Sistema ERP simplificado para **controle de produção industrial**, desenvolvido como projeto de portfólio, aplicando boas práticas de arquitetura Full Stack.

---

## 📌 Visão Geral

O sistema permite:

✔ Cadastro de Produtos  
✔ Cadastro de Matérias-primas  
✔ Associação Produto ↔ Matéria-prima (BOM – Bill of Materials)  
✔ Dashboard Industrial em tempo real  
✔ Controle de estoque base para produção  

Projeto desenvolvido com foco em:

- Arquitetura limpa
- Separação Front-end / Back-end
- API REST
- Dockerização completa
- Testes automatizados (Cypress)

---

## 🏗️ Arquitetura


production-control-api
│
├── production-control-api # Backend (Spring Boot)
├── production-control-front # Frontend (React + Vite)
└── docker-compose.yml # Orquestração completa


### Stack utilizada

### Backend
- Java 17
- Spring Boot 3
- Spring Data JPA
- Hibernate
- MySQL
- Maven

### Frontend
- React
- TypeScript
- Vite
- Recharts (Dashboard)
- Axios

### DevOps
- Docker
- Docker Compose

### Testes
- Cypress (E2E)

---

## ⚙️ Funcionalidades (RFs)

### RF005 — CRUD Produtos
- Criar
- Listar
- Editar
- Excluir

### RF006 — CRUD Matéria-Prima
- Gestão de estoque

### RF007 — Bill Of Materials
- Associação Produto x Matéria-prima

### RF008 — Dashboard Industrial
- Capacidade de produção
- Gráfico em tempo real
- Indicadores visuais

---

## 🐳 Executando com Docker (RECOMENDADO)

### Pré-requisitos

- Docker Desktop instalado

---

### Subir aplicação completa

Na raiz do projeto:

```bash
docker compose up --build
Serviços disponíveis
Serviço	URL
Frontend	http://localhost:5173

Backend API	http://localhost:8080

Swagger	http://localhost:8080/swagger
🧪 Executando Testes E2E (Cypress)
Instalar dependências (frontend)
cd production-control-front
npm install
Abrir Cypress
npx cypress open
Executar fluxo ERP completo

Arquivo:

cypress/e2e/erp-production-flow.cy.ts

O teste cobre:

Cadastro de Produto

Cadastro de Matéria-prima

Associação BOM

Validação Dashboard

▶️ Executando sem Docker
Backend
cd production-control-api
mvn spring-boot:run
Frontend
cd production-control-front
npm install
npm run dev
📊 Dashboard Industrial

O dashboard apresenta:

Produtos cadastrados

Gráfico de valores

Indicadores operacionais

Visual industrial moderno

🧠 Decisões Arquiteturais

Separação clara Front / API

API REST Stateless

Banco relacional para integridade

Componentização React

Docker para ambiente reproduzível

👨‍💻 Autor

Leandro Gonçalves

Projeto desenvolvido como demonstração técnica para avaliação prática Full Stack.

📌 Observações

Este projeto foi construído com foco em:

Código limpo

Organização enterprise

Padrão portfólio Senior

Facilidade de deploy


---

# ⭐ Resultado

Esse README passa imagem de:

✔ Desenvolvedor Senior  
✔ Projeto real corporativo  
✔ Arquitetura profissional  
✔ DevOps básico aplicado  
