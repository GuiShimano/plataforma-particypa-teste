# Particypa | UC-003: Inscrever-se em evento

Um participante identificado seleciona um evento e confirma seus dados. A API registra a inscrição após verificar o período, as vagas e a existência de inscrição ativa. Uma inscrição gratuita fica confirmada e recebe um QR Code. Uma inscrição paga reserva a vaga e fica pendente até seguir para o UC-004.

**Equipe:** Arthur Pedrinho de Paula, Guilherme Shimano Santana, Guilherme Henrique Viana Pichitelli Vitor e Gustavo Barbosa Bento.

## 1. Prepare o computador

Este roteiro usa o **Prompt de Comando do Windows (CMD)**. A aplicação usa **PostgreSQL no Supabase**. Para rodá-la, instale o Git e o Node.js 22.13 ou superior, com npm, e peça ao grupo acesso ao banco do projeto. O Docker Desktop é necessário apenas para o roteiro local da suíte automatizada.

- [Git para Windows](https://git-scm.com/install/windows)
- [Node.js](https://nodejs.org/pt-br/download)
- [Docker Desktop para Windows](https://docs.docker.com/desktop/setup/install/windows-install/)

Abra um CMD novo e confira as ferramentas:

```cmd
git --version
node -v
npm -v
```

## 2. Clone o repositório e instale as dependências

No Explorador, abra a pasta onde quer guardar o projeto. Clique na barra de endereço, digite `cmd` e pressione Enter. Execute os comandos:

```cmd
git clone https://github.com/Gus2207/plataforma-particypa.git
cd plataforma-particypa
npm ci
```

Se o GitHub pedir login, use uma conta com acesso ao repositório. Execute os próximos comandos na raiz do clone, onde estão `package.json` e `compose.yaml`.

## 3. Configure a conexão com o Supabase

1. No painel do projeto no Supabase, abra **Connect → Session pooler** e copie a URI PostgreSQL. Preencha o campo de senha com a **senha do banco de dados**. Se o grupo já forneceu a conexão completa, use esse valor.
2. Confira se `supabase-ca.crt` está na raiz, ao lado de `package.json`. Se estiver usando outro projeto Supabase com outro certificado, obtenha o certificado em **Database Settings** e use o arquivo correspondente à conexão.
3. Em um clone novo, rode os comandos abaixo para criar e editar o `.env`. Se já existir um `.env`, pule o comando `copy` e edite o arquivo que você já tem.

```cmd
copy .env.example .env
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
notepad .env
```

4. No Bloco de Notas, cole a chave gerada no valor de `JWT_SECRET` e preencha `DATABASE_URL` com a URI do Supabase. A conexão validada pelo grupo usa `sslmode=verify-full` e `sslrootcert=./supabase-ca.crt`. O formato abaixo é ilustrativo:

```dotenv
DATABASE_URL=postgresql://postgres.REF_DO_PROJETO:SENHA_CODIFICADA@HOST_DO_SESSION_POOLER:5432/postgres?sslmode=verify-full&sslrootcert=./supabase-ca.crt
```

Se a senha tiver caracteres especiais na URI, use a forma codificada. Se a URI já tiver parâmetros após `?`, separe os parâmetros novos com `&`. Deixe `TEST_DATABASE_URL` com o valor local do modelo para o passo 6. Salve com **Ctrl+S**. Mantenha a conexão e o `JWT_SECRET` no `.env` da sua máquina.

No PowerShell, o comando para copiar o modelo é `Copy-Item .env.example .env`. No Git Bash, macOS ou Linux, use `cp .env.example .env` e abra o arquivo em um editor de texto.

Referência: [Conexão PostgreSQL com TLS no Supabase](https://supabase.com/docs/guides/database/psql).

## 4. Rode o Particypa com o banco na nuvem

O banco de demonstração do grupo já foi inicializado. Para preparar **outro banco de demonstração**, execute `npm run db:init -- --demo` uma vez com a `DATABASE_URL` correspondente. O comando cria as tabelas e carrega eventos e contas fictícias.

Para usar o banco já preparado, execute na raiz do clone:

```cmd
npm run build
npm start
```

| Comando | Como saber que funcionou |
|---|---|
| `npm run build` | Aparece **built in …** e é criada a pasta `frontend/dist/`. |
| `npm start` | Aparece **Particypa disponível em http://127.0.0.1:3000** com as opções padrão. |

Deixe o terminal do `npm start` aberto e acesse [http://127.0.0.1:3000](http://127.0.0.1:3000). A página inicial deve mostrar **Entre no Particypa**. Esse endereço abre a aplicação que roda no seu computador. A aplicação acessa o banco na nuvem pela `DATABASE_URL`.

Se quiser conferir qual servidor a aplicação vai usar, execute este comando na raiz. Ele mostra só o nome do servidor:

```cmd
node --env-file=.env -e "try { console.log(new URL(process.env.DATABASE_URL).hostname) } catch { console.log('DATABASE_URL ausente ou invalida') }"
```

Para o **Session pooler** do Supabase, o nome termina em `.pooler.supabase.com`. Se aparecer `127.0.0.1` ou `localhost`, revise o valor de `DATABASE_URL` e reinicie o servidor.

## 5. Teste o fluxo no navegador

As contas de demonstração usam a senha **`ParticypaDemo2026!`**. Faça login como `maria@example.test`. As contas `joao@example.test` e `ana@example.test` também estão disponíveis.

| Cenário | Como testar | Resultado esperado |
|---|---|---|
| Inscrição gratuita | Em **Eventos**, abra **Oficina de desenvolvimento web** e clique em **Confirmar inscrição** com os dados já preenchidos. Depois, atualize o comprovante com F5. | Aparece **Inscrição confirmada**, com o QR Code e o código de identificação. O código permanece igual após atualizar. |
| Inscrição duplicada | Volte à mesma oficina com a mesma conta e tente confirmar novamente. | Aparece **Você já possui uma inscrição ativa neste evento.** |
| Inscrição paga | Abra **Workshop de fotografia**, confira a taxa de **R$ 30,00** e confirme. | Aparece **Aguardando pagamento**. O QR Code fica indisponível enquanto a inscrição estiver pendente. |
| Evento indisponível | Abra **Visita ao observatório**, **Encontro de robótica** e **Mostra de cinema**. | As telas indicam, respectivamente, evento lotado, cancelado e fora do período. |
| Dados inválidos | Abra um evento disponível, digite apenas `a` no campo de nome e tente confirmar. | Aparece uma mensagem de validação, o campo fica assinalado e o foco vai para o aviso. |
| Privacidade do comprovante | Em **Minhas inscrições**, abra o comprovante de Maria e copie a URL. Saia, entre como João e cole a URL copiada no navegador. | Aparece **Inscrição não encontrada**. |

As inscrições ficam salvas. Se Maria já tiver se inscrito na oficina, use João para repetir o teste gratuito. Para o teste de privacidade, use o comprovante de Maria enquanto estiver logado como João.

## 6. Rode os testes automatizados

O roteiro da suíte usa um PostgreSQL local separado para manter os dados de teste fora do banco do grupo. Mantenha `TEST_DATABASE_URL` apontando para o banco `particypa_test` do `.env.example`. A `DATABASE_URL` da aplicação continua apontando para o Supabase.

Abra o Docker Desktop, aguarde **Engine running** e, em outro CMD na raiz do clone, execute:

```cmd
docker compose up -d --wait postgres
npm test
```

Depois de **Healthy**, o resultado esperado é **10 testes aprovados e 0 falhas**. A suíte inicia sua própria instância da API e cria um esquema temporário no banco de testes. O servidor aberto no passo 4 pode ficar rodando.

Os cenários de concorrência incluem 20 participantes disputando 5 vagas, com 5 inscrições aceitas e 15 recusadas por lotação, e 10 pedidos simultâneos da mesma conta, com 1 inscrição aceita e 9 recusadas por duplicidade.

## Problemas comuns

| Sintoma | O que conferir |
|---|---|
| O Docker não consegue iniciar o banco de testes. | Abra o Docker Desktop e aguarde **Engine running**. Se o erro mencionar a porta 5432 em uso, libere-a ou ajuste a porta local no `compose.yaml` e na `TEST_DATABASE_URL`. |
| O servidor pede um `JWT_SECRET` válido. | Confira se existe um arquivo chamado `.env` na raiz e se você substituiu o valor de exemplo pela chave gerada. |
| O servidor pede o build da interface. | Rode `npm run build` e tente `npm start` novamente. |
| O navegador não abre a página. | Confira o endereço exibido pelo `npm start` e mantenha esse terminal aberto. |
| A aplicação não conecta ao Supabase. | Confira a URI do **Session pooler**, a senha do banco, o caminho do certificado em `sslrootcert` e se você iniciou o Node na raiz do clone. |
| A suíte pede `TEST_DATABASE_URL` ou não conecta. | Abra o `.env`, confira a URL do banco de testes e verifique se o PostgreSQL indicado nela está rodando. |

Para encerrar, pressione **Ctrl+C** no terminal do servidor. Se iniciou o PostgreSQL para os testes, rode `docker compose down` na raiz para parar o contêiner e preservar os dados locais.

## Onde está cada parte

| Caminho | Conteúdo |
|---|---|
| `frontend/src/main.jsx` e `frontend/src/style.css` | Telas React, navegação, busca, filtros, formulário e exibição do QR Code. |
| `backend/src/app.js` | API Express, autenticação, validação e rotas. |
| `backend/src/inscricoes.js` | Regras de inscrição, transação de vagas, consultas e geração do código do QR. |
| `backend/sql/` | Estrutura do banco e dados fictícios. |
| `backend/test/uc003.test.js` | Testes de integração e concorrência. |
| [Relatório da implementação](docs/relatorio-uc003.md) | Escopo, decisões, requisitos, resultados e evidências. |
| [Guia de publicação e Jira](docs/publicacao-e-jira.md) | Configuração de deploy e correspondência de tarefas e branches. |
| `1bim/` e `trab-final-UC003/arquivos/` | Documentação e diagramas originais do grupo. |
