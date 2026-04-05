# Projeto de Aprendizado com Docker

Este projeto é uma aplicação React simples containerizada com Docker, criada com o objetivo de aprender os conceitos básicos do Docker para futuros projetos de backend e outras aplicações.

## Objetivo

O principal foco deste projeto é fornecer uma introdução prática ao uso do Docker, incluindo:
- Criação de imagens Docker
- Execução de containers
- Gerenciamento de aplicações em ambientes isolados
- Preparação para projetos mais complexos, como aplicações backend, bancos de dados e microsserviços

## Pré-requisitos

Antes de começar, certifique-se de ter instalado:
- [Node.js](https://nodejs.org/) (versão 14 ou superior)
- [Docker](https://www.docker.com/get-started)

## Estrutura do Projeto

- `Dockerfile`: Define a imagem Docker para a aplicação React
- `package.json`: Dependências e scripts do Node.js
- `src/`: Código fonte da aplicação React
- `public/`: Arquivos estáticos

## Como Usar

### 1. Construir a Imagem Docker

Execute o comando abaixo para construir a imagem Docker:

```bash
docker build -t docker-test .
```

### 2. Executar o Container

Após construir a imagem, execute o container:

```bash
docker run -p 3000:3000 docker-test
```

A aplicação estará disponível em [http://localhost:3000](http://localhost:3000).


## Comandos Úteis do Docker

- **Listar containers em execução:**
  ```bash
  docker ps
  ```

- **Parar um container:**
  ```bash
  docker stop <container_id>
  ```

- **Remover uma imagem:**
  ```bash
  docker rmi docker-test
  ```

## Aprendizados

Este projeto cobre conceitos fundamentais do Docker:
- **Imagens**: Como criar imagens personalizadas a partir de um Dockerfile
- **Containers**: Execução de aplicações isoladas
- **Portas**: Mapeamento de portas entre host e container
- **Volumes**: (Futuro) Persistência de dados

Para projetos futuros, você pode expandir isso para incluir bancos de dados, APIs REST, e orquestração com Docker Compose.

## Recursos Adicionais

- [Documentação Oficial do Docker](https://docs.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Tutoriais sobre Containerização](https://docker-curriculum.com/)

---

Primeiros passos aprendendo Docker! 🚀
