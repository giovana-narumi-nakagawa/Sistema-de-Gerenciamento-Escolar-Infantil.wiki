Guia de Instalação das Ferramentas Necessárias
Guia de Instalação das Ferramentas Necessárias
Antes de rodar o projeto, você precisa instalar algumas ferramentas fundamentais para garantir que o sistema funcione, o docker e o docker compose.

Como instalar o Docker no windows

Acesse https://docs.docker.com/docker-for-windows/install/

Baixe o instalador do Docker Desktop para Windows

Execute o instalador e siga as instruções

Depois de instalado, reinicie o computador (se solicitado)

Para verificar a instalação, abra o PowerShell ou Prompt de Comando e digite:

```sh
docker --version
```

Caso apareça a versão do Docker, a instalação deu certo.

## Como usar:
Pré-requisitos:
Ter o Docker , Docker Compose e o MondoDB instalados na máquina.

Passo 1: Instalar o npm e todas as suas dependências:
```sh
npm install
```

Passo 2: Construindo as Imagens Docker
Dentro da raiz do projeto (onde está o seu Dockerfile e docker-compose.yml), execute o seguinte comando para construir as imagens:

```sh
docker compose build
```

Passo 3: Subindo os Containers (Backend + Banco de Dados)
Depois da build, inicie os containers com:

```sh
docker compose up
```
Antes do próximo passo, aguarde carregar totalmente, e em seguida, aperte as teclas ctrl + C

Para rodar os containers em segundo plano:
```sh
docker compose up -d
```
Passo 4: Rodar o servidor com:
```sh
node server.js
```

Passo 5: Verificar se o Backend está rodando
Por padrão, o backend ficará disponível em:

```sh
http://localhost:3000/
```

Passo 6: Interagindo com as Rotas da API
Temos alguns exemplos de como você pode testar as rotas usando um cliente HTTP, como por exemplo o Insomnia

Recurso    Método    URL    Exemplo de Uso
Listar todos os alunos    GET    http://localhost:3000/alunos    Retorna lista de alunos

Cadastrar novo aluno    POST    http://localhost:3000/alunos    Enviar JSON com os dados do aluno

Atualizar um aluno    PUT    http://localhost:3000/alunos/%7Bid%7D    Atualiza aluno com ID específico

Deletar um aluno    DELETE    http://localhost:3000/alunos/%7Bid%7D    Remove aluno com ID específico