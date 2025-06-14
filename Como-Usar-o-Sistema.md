Pré-requisitos:
Ter o Docker e o Docker Compose instalados na máquina.

Passo 1: Construindo as Imagens Docker
Dentro da raiz do projeto (onde está o seu Dockerfile e docker-compose.yml), execute o seguinte comando para construir as imagens:

```sh
docker-compose build
```

Passo 2: Subindo os Containers (Backend + Banco de Dados)
Depois da build, inicie os containers com:

```sh
docker-compose up
```

Se quiser rodar os containers em segundo plano:
```sh
docker-compose up -d
```

Passo 3: Verificar se o Backend está rodando
Por padrão, o backend ficará disponível em:

```sh
http://localhost:3000/
```

Passo 4: Interagindo com as Rotas da API
Temos alguns exemplos de como você pode testar as rotas usando um cliente HTTP, como por exemplo o Insomnia

Recurso    Método    URL    Exemplo de Uso
Listar todos os alunos    GET    http://localhost:3000/alunos    Retorna lista de alunos

Cadastrar novo aluno    POST    http://localhost:3000/alunos    Enviar JSON com os dados do aluno

Atualizar um aluno    PUT    http://localhost:3000/alunos/%7Bid%7D    Atualiza aluno com ID específico

Deletar um aluno    DELETE    http://localhost:3000/alunos/%7Bid%7D    Remove aluno com ID específico
