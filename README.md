# Desafio DIO: Blog Python na Azure

Projeto desenvolvido para o desafio **Armazenando dados de um E-Commerce na Cloud** com foco em hospedagem de aplicacoes web na Azure.

## Objetivo

Criar um blog simples em Python para demonstrar o ciclo completo de desenvolvimento e deploy na nuvem usando:
- Azure App Service
- Azure Container Apps

## Tecnologias

- Python 3.12
- Flask
- Flask-SQLAlchemy
- SQLite (ambiente de estudo)
- Gunicorn
- Docker

## Estrutura do projeto

- `app.py`: aplicacao Flask com rotas, modelo e inicializacao do banco.
- `templates/`: paginas HTML (inicio, novo post e sobre).
- `static/styles.css`: estilo visual responsivo.
- `requirements.txt`: dependencias Python.
- `Dockerfile`: empacotamento para Azure Container Apps.
- `startup.txt`: comando de inicializacao para App Service Linux.

## Funcionalidades

- Listagem de posts em ordem de criacao
- Cadastro de novo post
- Persistencia local com SQLite
- Layout responsivo e visual customizado

## Como executar localmente

1. Crie e ative um ambiente virtual:

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
```

2. Instale as dependencias:

```bash
pip install -r requirements.txt
```

3. Execute a aplicacao:

```bash
python app.py
```

4. Acesse no navegador:

```text
http://localhost:8000
```

## Deploy no Azure App Service (Linux)

1. Crie um App Service Web App (runtime Python 3.12).
2. Configure o comando de startup:

```text
gunicorn --bind=0.0.0.0:8000 app:app
```

3. Publique o codigo pelo GitHub Actions, ZIP deploy ou Azure CLI.
4. Valide a URL publica da aplicacao.

## Deploy no Azure Container Apps

1. Gere a imagem Docker:

```bash
docker build -t cloudblog:1.0 .
```

2. Envie para um registry (ACR ou Docker Hub).
3. Crie o Container App apontando para a imagem publicada.
4. Configure porta 8000 e acesso externo.

## Insights e aprendizados

- App Service acelera o deploy de apps web Python sem precisar gerenciar infraestrutura.
- Container Apps oferece flexibilidade para padronizar ambientes com Docker.
- Separar `requirements.txt`, `Dockerfile` e comando de inicializacao facilita CI/CD.
- Mesmo em projeto pequeno, organizar templates e estilos melhora manutencao.

## Evidencias

Adicione aqui seus prints:

- Print da pagina inicial
- Print da tela de novo post
- Print do recurso criado na Azure
- Print da aplicacao em execucao na URL publica

Exemplo:

```text
![Home](./docs/prints/home.png)
![Novo post](./docs/prints/new-post.png)
```

## Autor

Substitua este bloco com seu nome e o link do seu GitHub.
