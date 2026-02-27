# Cadastro de Tarefas (SQLite)

Este diretório pretende ser um pequeno projeto de cadastro/gerenciador de tarefas utilizando SQLite como banco de dados por meio do ORM Sequelize.

No entanto, ao inspecionar o código atual percebe-se que:

- A maior parte da lógica está no front-end, em `front-end/index.html`, `script.js` e `style.css`. Trata-se de um gerenciador de tarefas simples que mantém as tarefas em memória e não persiste em nenhum banco de dados.
- Os arquivos do back-end (`back-end/server.js`, `back-end/routes/tarefaRoutes.js` e `back-end/controllers/tarefaControllers.js`) estão vazios.
- Existe um modelo `back-end/models/tarefa.js` que define uma entidade `Tarefa` usando Sequelize, mas não há nenhuma configuração de banco (`database/db.js` está ausente) nem uso desse modelo em controllers ou rotas.
- O `package.json` provavelmente conterá dependências, mas sem implementação não há um servidor funcional.

## Estrutura atual

```
cadastro-tarefas-sqlite/
├─ package.json           # informações de dependências (Sequelize, etc.)
├─ back-end/              # pretendido para servidor Node.js
│  ├─ models/
│  │  └─ tarefa.js        # definição do modelo Sequelize
│  ├─ controllers/        # vazio
│  ├─ routes/             # vazio
│  └─ server.js           # vazio
└─ front-end/             # interface de usuário standalone
   ├─ index.html
   ├─ script.js           # lógica das tarefas em memória
   └─ style.css
```

## Funcionamento

No estado atual, o sistema **não** utiliza SQLite e não persiste nenhum dado. O front-end só manipula uma lista de tarefas enquanto a página estiver aberta. Os arquivos de back-end foram deixados em branco, indicando que a implementação do servidor e do acesso ao banco de dados ainda precisa ser feita.

### Para completar o projeto

1. Criar o arquivo `back-end/database/db.js` com a configuração do Sequelize para um banco SQLite.
2. Implementar os controllers (`tarefaControllers.js`) para criar, listar, atualizar e excluir tarefas usando o modelo `Tarefa`.
3. Definir rotas em `tarefaRoutes.js` que chamem os controllers.
4. Inicializar o servidor em `server.js` e conectar o banco.
5. Ajustar o front-end (`script.js`) para realizar requisições HTTP ao back-end em vez de manipular a lista local.

## Uso atual

Abra `front-end/index.html` em um navegador para testar o gerenciador de tarefas local. A interface permite criar tarefas, alterar status e removê-las, mas tudo é perdido ao recarregar a página.

---

Este README serve como ponto de partida e documentação do estado atual do projeto. A implementação completa de um cadastro de tarefas com SQLite ainda precisa ser realizada.