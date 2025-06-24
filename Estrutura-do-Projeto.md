```plaintext
Sistema-de-Gerenciamento-Escolar-Infantil

📦 raiz-do-projeto
├── 📁 Core
│   ├── 📁 CommandCore
│   │   ├── commandCliParams.js
│   │   ├── createCommandManager.js
│   │   ├── listCommands.js
│   │   └── registerCommands.js
│   ├── 📁 MigrationCore
│   │   ├── MigrationMaganer.js
│   │   ├── getExecutedMigrations.js
│   │   └── getLastStep.js
│   ├── 📁 QueueCore
│   │   ├── createJob.js
│   │   ├── createWorker.js
│   │   ├── registerJobs.js
│   │   └── resolveParams.js
│   ├── 📁 RouteCore
│   │   ├── getPathFromRegex.js
│   │   └── recursiveGetRoutes.js
│   ├── 📁 SwaggerCore
│       ├── createSwaggerDocs.js
│       └── swaggerGenerate.js
│   └── getFilesWithContents.js
├── 📁 Mer e Der
│   ├── Der.jpg
│   └── Mer.jpg
├── 📁 app
│   ├── 📁 controllers
│   │   ├── alunoController.js
│   │   ├── atividadeController.js
│   │   ├── chatbotController.js
│   │   ├── presencaController.js
│   │   ├── responsavelController.js
│   │   ├── turmaController.js
│   │   └── usuarioController.js
│   ├── 📁 middleware
│   │   └── auth.js
│   └── 📁 models
│       ├── alunoModel.js
│       ├── atividadeModel.js
│       ├── chatbotModel.js
│       ├── presencaModel.js
│       ├── responsavelModel.js
│       ├── turmaModel.js
│       └── usuarioModel.js
├── 📁 bootstrap
│   └── app.js
├── 📁 config
│   ├── constants.js
│   ├── db.js
│   ├── sequelize.js
│   ├── sequelize_relations.js
│   └── swagger.js
├── 📁 docker
│   ├── Dockerfile
│   ├── Dockerfile-nginx
│   └── Dockerfiledb
├── 📁 docs
│   ├── 01-loginDoc.js
│   ├── 02-colaboradorDoc.js
│   ├── 03-projetoDoc.js
│   ├── 04-todoDoc.js
│   ├── 05-colaboradorProjetoDoc.js
│   └── 06-userDoc.js
├── 📁 Mer e Der
│   ├── der.jpg
│   └── mer.jpg
├── 📁 node_modules
├── 📁 public
│   └── index.js
├── 📁 routes
│   ├── 📁 api
│   │   ├── alunoRoutes.js
│   │   ├── atividadeRoutes.js
│   │   ├── chatbotRoutes.js
│   │   ├── presencaRoutes.js
│   │   ├── professorRoutes.js
│   │   ├── responsavelRoutes.js
│   │   ├── turmaRoutes.js
│   │   └──  usuarioRoutes.js
│   ├── api.js
│   ├── routes.js
│   ├── web.js
├── .env
├── .env.example
├── .gitignore
├── docker-compose.yml
├── insomnia.yaml
├── n-nginx.conf
├── package.json
├── package-lock.json
├── readme.md
├── script.sql
├── server.js
└── swaggerJson.js

```