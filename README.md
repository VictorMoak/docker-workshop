# 🐳 Docker: do Zero à Prática

Repositório da oficina de Docker — material e passos para instalar Docker, criar imagens, usar Docker Compose e rodar uma API Node.js com MongoDB.

---

## 📋 Sobre a oficina

**Instrutor:** Victor Moak  
**Ambiente:** Linux (Ubuntu, Debian, Mint ou similar)

Nesta oficina você vai:

- Instalar e configurar o Docker no Linux
- Executar containers e conhecer comandos básicos
- Criar uma imagem com **Dockerfile**
- Orquestrar serviços com **Docker Compose**
- Subir uma API Node.js + Express conectada ao **MongoDB**

---

## 📁 Estrutura do repositório

```
docker-workshop/
├── README.md           # Este arquivo
├── docs/
│   └── guide.md        # Apostila completa da oficina
└── (durante a oficina)
    ├── backend/        # API Node.js + Dockerfile
    └── docker-compose.yml
```

O guia passo a passo está em **[docs/guide.md](docs/guide.md)**.

---

## 🚀 Início rápido (após seguir o guide)

Com Docker instalado e o projeto montado conforme o guia:

```bash
# Subir API + MongoDB
docker compose up -d --build

# Ver logs
docker compose logs -f

# Parar tudo
docker compose down
```

- **API:** http://localhost:3000  
- **MongoDB:** porta `27017`

---

## 📖 Documentação

- [Apostila da oficina (guide.md)](docs/guide.md) — instalação, comandos, Dockerfile e Docker Compose
- [Docker — Install on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

---

## 📄 Licença

Material de uso educacional. Consulte o instrutor para dúvidas ou reutilização.
