# TODOapp

Aplicação de exemplo em Angular para gerenciar tarefas (TODO).

Esta pequena aplicação demonstra conceitos básicos de uma lista de tarefas: criação de tarefas, itens associados a cada tarefa e marcação de conclusão. É útil como base para aprender Angular e TypeScript ou para servir como ponto de partida em projetos pessoais.

## Principais funcionalidades

- Criar, editar e remover tarefas.
- Adicionar itens (sub-tarefas) a uma tarefa.
- Marcar itens e tarefas como concluídos.
- Reload automático durante o desenvolvimento.

## Tecnologias

- Angular (projeto gerado com Angular CLI v21.2.7)
- TypeScript
- Vitest para testes unitários

## Pré-requisitos

- Node.js (recomenda-se versão LTS atual)
- npm (ou yarn)

## Como rodar (desenvolvimento)

1. Instale dependências:

```bash
npm install
```

2. Inicie o servidor de desenvolvimento:

```bash
npm start
# ou
ng serve
```

Abra `http://localhost:4200/` no navegador. O aplicativo recarrega automaticamente ao modificar arquivos fonte.

## Build para produção

```bash
ng build --configuration production
# ou, se houver script no package.json:
npm run build
```

Os artefatos serão gerados na pasta `dist/`.

## Testes

Executar testes unitários:

```bash
npm test
```

## Estrutura do projeto (visão rápida)

- `src/` — código-fonte da aplicação
	- `app/` — módulos e componentes principais (`app.ts`, `app-module.ts`, `tarefa.ts`)
	- `app/item/` — componente `item` com sua lógica e estilos
- `angular.json` — configuração do workspace Angular

## Contribuição

Pull requests são bem-vindos. Para mudanças maiores, abra uma issue primeiro descrevendo a proposta.

## Licença

Projeto sem licença definida — adicione uma `LICENSE` se desejar publicar.

---

Se quiser, posso também:

- traduzir os comentários do código para português
- adicionar scripts úteis em `package.json` (ex.: `start`, `build`, `test`)
- criar instruções de contribuição mais detalhadas

Diga o que prefere que eu faça em seguida.
