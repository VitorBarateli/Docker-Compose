# 🐳 Docker Compose + Apache

Projeto utilizando **Docker Compose** para executar uma aplicação web HTML em um container **Apache HTTP Server**.

---

## 📋 Objetivo

O objetivo deste projeto é demonstrar a utilização do Docker Compose para orquestrar um container Apache responsável por servir uma aplicação web estática desenvolvida com HTML, CSS e JavaScript.

---

## 🚀 Tecnologias utilizadas

- Docker
- Docker Compose
- Apache HTTP Server
- HTML5
- CSS3
- JavaScript

---

## 📁 Estrutura do projeto

```text
.
├── docker-compose.yml
├── README.md
└── website
    ├── index.html
    ├── style.css
    └── script.js
```

---

## ▶️ Como executar

Clone o repositório:

```bash
git clone https://github.com/VitorBarateli/Docker-Compose.git
```

Entre na pasta do projeto:

```bash
cd docker-compose
```

Execute:

```bash
docker compose up
```

---

## 🌐 Acesso

Após iniciar os containers, acesse:

```
http://localhost:8080
```