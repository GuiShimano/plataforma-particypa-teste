# Particypa — UC-003 · Inscrever-se em evento

Um participante identificado seleciona um evento e confirma seus dados. A API registra a inscrição após verificar o período, as vagas e a existência de inscrição ativa. Uma inscrição gratuita fica confirmada e recebe um QR Code. Uma inscrição paga reserva a vaga e fica pendente até seguir para o UC-004.

**Equipe:** Arthur Pedrinho de Paula, Guilherme Shimano Santana, Guilherme Henrique Viana Pichitelli Vitor e Gustavo Barbosa Bento.

## Como rodar localmente

Você precisa de Node.js 22.13 ou superior, npm e um PostgreSQL. Os comandos abaixo sobem o PostgreSQL 17 com Docker Compose. No Windows, use o Git Bash ou siga as alternativas de PowerShell indicadas abaixo.

```bash
npm ci
cp .env.example .env
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

No PowerShell, use `Copy-Item .env.example .env` no lugar de `cp`. Copie a chave gerada para o campo `JWT_SECRET` do arquivo `.env`.

```bash
docker compose up -d --wait postgres
npm run db:init -- --demo
npm run build
npm start
```

Abra [http://127.0.0.1:3000](http://127.0.0.1:3000). A conta **maria@example.test** usa a senha **ParticypaDemo2026!**. Também estão disponíveis `joao@example.test` e `ana@example.test`, com a mesma senha fictícia. O seed inicial é executado com `--demo`; omita essa opção ao preparar um banco sem contas de demonstração.

Para usar PostgreSQL já instalado, configure `DATABASE_URL` e `TEST_DATABASE_URL` para dois bancos existentes e pule o comando do Docker. Use uma conta com permissão para criar as tabelas do aplicativo e, no banco de testes, criar esquemas. Se a porta 5432 estiver ocupada, ajuste o mapeamento do Compose e ambas as URLs.

## Como demonstrar

| Ação | Resultado esperado |
|---|---|
| Entre como Maria e selecione **Oficina de desenvolvimento web**. Confirme a inscrição. | A inscrição fica confirmada e exibe QR Code e código de identificação. Atualizar a página preserva o mesmo código. |
| Volte à oficina e tente se inscrever novamente. | A mensagem de inscrição ativa duplicada aparece. Em um banco já usado, este pode ser o primeiro resultado. Use João para testar o primeiro fluxo com outra conta. |
| Selecione **Workshop de fotografia** e confirme. | A taxa é apresentada e a inscrição fica pendente. O QR Code fica indisponível até a confirmação do pagamento. |
| Abra **Visita ao observatório**, **Encontro de robótica** e **Mostra de cinema**. | A tela informa, respectivamente, evento lotado, cancelado e fora do período. |
| No formulário, use o nome `a` e confirme. | A interface mostra um erro de validação, move o foco para o aviso e associa o erro ao campo. |
| Abra **Minhas inscrições**, copie a URL de um comprovante, saia e entre como João. Abra a URL copiada. | A aplicação exibe “Inscrição não encontrada”. Teste com um comprovante da Maria. |

Execute a suíte automatizada em outra janela do terminal. Ela cria um esquema temporário no banco indicado por `TEST_DATABASE_URL` e o remove ao terminar.

```bash
npm test
```

A suíte testa API e PostgreSQL reais. Entre os cenários, vinte participantes disputam cinco vagas e dez solicitações simultâneas da mesma conta tentam criar a mesma inscrição. Os resultados esperados são, respectivamente, cinco confirmações e quinze rejeições por lotação, e uma confirmação e nove rejeições por duplicidade.

## Onde está cada parte

| Caminho | Conteúdo |
|---|---|
| `frontend/src/main.jsx` e `style.css` | Telas React, navegação, busca, filtros, formulário e exibição do QR Code. |
| `backend/src/app.js` | API Express, autenticação, validação e rotas. |
| `backend/src/inscricoes.js` | Regras de inscrição, transação de vagas, consultas e geração do código do QR. |
| `backend/sql/` | Estrutura do banco e dados fictícios. |
| `backend/test/uc003.test.js` | Testes de integração e de concorrência. |
| [Relatório da implementação](docs/relatorio-uc003.md) | Escopo, decisões, requisitos, resultados e evidências. |
| [Guia de publicação e Jira](docs/publicacao-e-jira.md) | Configuração de deploy e correspondência de tarefas e branches. |
| `1bim/` e `trab-final-UC003/arquivos/` | Documentação e diagramas originais do grupo. |

Pare o servidor com Ctrl+C. Use `docker compose down` para parar o banco local e preservar os dados.
