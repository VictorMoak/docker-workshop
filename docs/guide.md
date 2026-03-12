# 🐳 Docker: do Zero à Prática

> **Apostila da Oficina**  
> **Instrutor:** Victor Moak  
> **Ambiente:** Linux

---

## 1. Introdução

Docker é uma plataforma que permite empacotar aplicações e suas dependências em unidades chamadas **containers**. Esses containers garantem que a aplicação funcione da mesma forma em qualquer ambiente, seja no computador do desenvolvedor, em um servidor ou na nuvem.

Um dos problemas mais comuns no desenvolvimento de software é a **diferença entre ambientes**.

### Exemplo clássico

| Ambiente        | Versão   |
|----------------|----------|
| Desenvolvedor 1 | Node 18  |
| Desenvolvedor 2 | Node 20  |
| Servidor       | Node 16  |

Isso pode gerar incompatibilidades e erros. Docker resolve esse problema ao criar **ambientes padronizados e isolados**.

### Nesta oficina você irá

- Instalar Docker
- Executar containers
- Criar sua própria imagem com Dockerfile
- Orquestrar containers com Docker Compose
- Executar uma API conectada a um banco de dados MongoDB

---

## 2. Pré-requisitos

- Computador com Linux (Ubuntu, Debian, Mint ou similar)
- Acesso ao terminal
- Conexão com internet
- Permissão para instalar softwares

> **Dica:** Verifique se o sistema está atualizado antes de começar.

Abra o terminal e execute:

```bash
sudo apt update
sudo apt upgrade
```

---

## 3. Instalação do Docker no Linux

### 3.1 Atualizar repositórios

```bash
sudo apt update
```

### 3.2 Instalar dependências necessárias

```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```

Esses pacotes permitem que o sistema acesse repositórios externos de forma segura.

### 3.3 Adicionar chave oficial do Docker

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### 3.4 Adicionar repositório do Docker

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

### 3.5 Atualizar novamente os repositórios

```bash
sudo apt update
```

### 3.6 Instalar Docker

**Instalação básica:**

```bash
sudo apt install docker-ce
```

**Ou mais completo:**

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 3.7 Verificar instalação

```bash
docker --version
```

Se a instalação estiver correta, o terminal mostrará algo semelhante a:

```
Docker version 29.x.x
```

**Referência:** [Documentação oficial - Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

---

## 4. Executando Docker sem sudo

Por padrão, Docker exige permissões administrativas. Para evitar usar `sudo` sempre, adicione seu usuário ao grupo `docker`:

```bash
sudo usermod -aG docker $USER
```

Agora **reinicie a sessão do usuário** ou o computador, ou recarregue o grupo:

```bash
newgrp docker
```

Após reiniciar, teste:

```bash
docker run hello-world
```

---

## 5. Testando o Docker

Execute o primeiro container:

```bash
docker run hello-world
```

### O que acontece nesse comando

1. Docker procura a imagem `hello-world`
2. Se não existir localmente, faz download
3. Cria um container
4. Executa o programa
5. Exibe mensagem de sucesso

---

## 6. Comandos básicos do Docker

| Ação                    | Comando                          |
|-------------------------|----------------------------------|
| Listar imagens          | `docker images`                  |
| Containers em execução  | `docker ps`                      |
| Todos os containers     | `docker ps -a`                   |
| Parar um container      | `docker stop ID_DO_CONTAINER`    |
| Remover um container    | `docker rm ID_DO_CONTAINER`      |
| Remover uma imagem      | `docker rmi NOME_DA_IMAGEM`      |

---

## 7. Executando um servidor com Docker

Execute um servidor web usando Nginx:

```bash
docker run -d -p 8080:80 nginx
```

### Explicação do comando

| Parte      | Significado                          |
|------------|--------------------------------------|
| `docker run` | Cria e executa um container        |
| `-d`         | Executa em segundo plano           |
| `-p`         | Mapeamento de portas               |
| `nginx`      | Imagem utilizada                   |

**Formato do mapeamento:** `porta_da_maquina:porta_do_container`

No exemplo `8080:80`:
- **Porta 8080** do computador → redireciona para → **Porta 80** do container

### Testar no navegador

Abra: **http://localhost:8080**

Você verá a página padrão do Nginx.

---

## 8. Criando um projeto backend

Vamos criar uma API simples em Node.js.

**Estrutura de pastas:**

```
docker-workshop/
└── backend/
    └── src/
```

---

## 9. Criando o package.json

Dentro da pasta `backend`, crie o arquivo `package.json`:

```json
{
  "name": "docker-api",
  "version": "1.0.0",
  "main": "src/server.js",
  "scripts": {
    "start": "node src/server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^7.6.0"
  }
}
```

---

## 10. Criando o servidor

Crie o arquivo `src/server.js`:

```javascript
const express = require('express');
const mongoose = require('mongoose');

const app = express();

mongoose.connect('mongodb://mongo:27017/dockerdb')
  .then(() => console.log('MongoDB conectado'))
  .catch(err => console.error(err));

app.get('/', (req, res) => {
  res.send('API rodando com Docker');
});

app.listen(3000, () => {
  console.log('Servidor rodando na porta 3000');
});
```

Esse código cria:

- Um servidor Express
- Conexão com MongoDB
- Uma rota simples (`/`)

---

## 11. Criando o Dockerfile

Dentro da pasta `backend`, crie o arquivo `Dockerfile`:

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

### Explicação das instruções

| Instrução | Descrição |
|-----------|-----------|
| **FROM** | Define a imagem base. |
| **WORKDIR** | Define o diretório de trabalho dentro do container. |
| **COPY** | Copia arquivos para dentro do container. |
| **RUN** | Executa comandos durante a construção da imagem. |
| **EXPOSE** | Documenta a porta utilizada. |
| **CMD** | Comando executado quando o container iniciar. |

---

## 12. Construindo a imagem

Na pasta principal do projeto:

```bash
docker build -t minha-api ./backend
```

Esse comando:

- Lê o Dockerfile
- Constrói a imagem
- Cria uma imagem chamada `minha-api`

---

## 13. Executando o container

```bash
docker run -p 3000:3000 minha-api
```

Abra no navegador: **http://localhost:3000**

---

## 14. Utilizando Docker Compose

Docker Compose permite gerenciar **vários containers** ao mesmo tempo.

No nosso caso teremos:

- **API** (backend Node.js)
- **Banco de dados** (MongoDB)

---

## 15. Criando docker-compose.yml

Na pasta **principal** do projeto (não dentro de `backend`), crie `docker-compose.yml`:

```yaml
services:

  api:
    build: ./backend
    ports:
      - "3000:3000"
    depends_on:
      - mongo

  mongo:
    image: mongo
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db

volumes:
  mongo_data:
```

> **Nota:** O `build` foi ajustado para `./backend` pois o Dockerfile está dentro dessa pasta.

---

## 16. Explicação do Compose

| Elemento   | Significado |
|------------|-------------|
| **services** | Define os serviços da aplicação. |
| **api**      | Nosso backend. |
| **mongo**    | Banco de dados. |
| **ports**    | Mapeamento de portas. |
| **depends_on** | Dependência entre serviços (API espera o Mongo). |
| **volumes** | Persistência de dados. |

---

## 17. Subindo a aplicação completa

```bash
docker compose up -d --build
```

Esse comando:

- Constrói a imagem
- Inicia os containers
- Executa em segundo plano (`-d`)

---

## 18. Verificando containers

```bash
docker ps
```

Você verá dois containers: **API** e **MongoDB**.

---

## 19. Verificando logs

```bash
docker compose logs -f
```

Isso mostra os logs em tempo real. Use `Ctrl+C` para sair.

---

## 20. Parando os containers

```bash
docker compose down
```

Isso encerra todos os serviços.

---

## 21. Persistência de dados

O MongoDB utiliza um volume chamado **mongo_data**. Isso garante que os dados **não sejam perdidos** quando o container for reiniciado ou recriado.

---

## 22. Conclusão

Durante esta oficina você aprendeu a:

- Instalar Docker
- Executar containers
- Criar imagens com Dockerfile
- Utilizar Docker Compose
- Executar uma API com banco de dados

Esses conceitos são utilizados em ambientes profissionais para desenvolvimento e deploy de aplicações.

---

## 23. Próximos passos

Para aprofundar seus conhecimentos em Docker:

- **Multi-stage builds** — imagens mais leves
- **Docker em produção** — boas práticas
- **Docker com Nginx** — proxy reverso
- **Docker com CI/CD** — pipelines de deploy
- **Kubernetes** — orquestração em escala

> Docker é hoje uma das tecnologias mais importantes no ecossistema de desenvolvimento moderno. Dominar containers permite criar ambientes **reproduzíveis**, **escaláveis** e **confiáveis**.
