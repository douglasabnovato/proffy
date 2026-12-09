# MVP — proffy

> Revisto em 18/11/2026 (ciclo de 18/11/2026: critério 10 reconferido pela API às 19h59) e em 07/12/2026, com a `master` de 19/11/2026 (PR #53, commit `9d63f26`). Nível: **Estudo (N1)**. Os critérios 5 e 7 não se aplicam ao N1 e saem da conta. Testado no Windows, com Node 22.23.4 e `npm ci` sem contorno (o `better-sqlite3` 13 traz o binário pronto, #41), e no CI (Ubuntu, Node 22). Não houve teste com pessoas nem em aparelho real.

**Nível:** N1
**Resumo:** 9 de 10 aplicáveis atendidos
**Finalizado:** sim

O critério que falta depende do responsável e tem issue com o rótulo `depende-do-responsavel`: 9 (#28). O critério 10 passou a Atende em 18/11/2026: o ruleset da `master` exige o check `raiz` (#27).

## Critérios (07/12/2026)

CI de referência: [run 44525558745](https://github.com/douglasabnovato/proffy/actions/runs/44525558745) da `master`, no commit `9d63f26` (merge do PR #53, 19/11/2026), jobs `raiz` (15 de 15) e `e2e` (3 passed) verdes.

| # | Critério | Como verificar | Situação | Evidência e data |
|---|---|---|---|---|
| 1 | Problema e público claros | Dá para explicar em uma frase | Atende: quem dá aulas se cadastra, e quem estuda encontra professores por matéria, dia, hora e preço. | README, 15/11/2026 |
| 2 | Hipótese a validar | Aposta escrita, com meta | Atende: seção "Hipótese", com meta e "saberemos quando"; sem validação com pessoas. | Seção "Hipótese", 15/11/2026 |
| 3 | Fluxo principal completo | Uma pessoa conclui sem ajuda | Atende: `e2e/fluxo.e2e.js` no Chromium, no modo claro (o app não tem tema escuro próprio): envio vazio mostra 7 mensagens; cadastro com 2 horários leva a "Cadastro concluído!"; a busca só pela matéria mostra o cartão com os 2 horários; quarta 15:00 acha, quarta 18:00 não; "Até R$" 80,00 não acha e 80,50 acha; o contato redireciona (302) a `wa.me` com o texto da aula; a inicial mostra a conexão contada. | `npm run test:e2e` no job `e2e` do [run 44525558745](https://github.com/douglasabnovato/proffy/actions/runs/44525558745) da `master`, 19/11/2026: 3 passed. Antes: run 43797215558 (PR #45), 16/11/2026 |
| 4 | Escopo enxuto | O que não entra está registrado | Atende: seção "Fora do MVP". | 15/11/2026 |
| 5 | Medição de uso | A métrica principal é coletada | Não se aplica (N1). | Decisão 2 do processo |
| 6 | Falhas tratadas | Erro, vazio e carregamento têm resposta | Atende: dados inválidos dão 422 com mensagens (também na tela, 7 mensagens); filtro inválido não busca e pede a matéria; preço inválido é ignorado; busca sem resultado diz "Nenhum professor encontrado"; rota e aula inexistentes dão 404; falha interna dá 500 sem vazar o detalhe. | `npm test` no job `raiz` do [run 44525558745](https://github.com/douglasabnovato/proffy/actions/runs/44525558745) da `master`, 19/11/2026: 15 de 15, `# skipped 0`. Antes: run 43795292316, 15/11/2026: 13 de 13 |
| 7 | Desempenho aceitável | LCP de até 2,5 s no celular | Não se aplica (N1). Sem publicação: `proffy.onrender.com` serve o projeto de outra pessoa (`theme-color` `#2E6D6E`) desde 15/11/2026, e de novo em 09/12/2026 (HTTP 200); o `proffy-estudo.onrender.com`, o nome deste projeto, responde 404 em 09/12/2026. | #26 |
| 8 | Acessibilidade básica | axe e teclado | Atende: axe (WCAG 2.1 A e AA) sem violações em início, "Dar aulas" com erros, sucesso, busca com e sem resultado e inicial com conexão, em 1280 px, no modo claro (o app não tem tema escuro próprio: nenhum CSS usa `prefers-color-scheme`); início, busca e "Dar aulas" também em 375 px, sem rolagem horizontal; contorno de foco nos 4 campos da busca pelo teclado. O teste achou contraste de 3,49 no botão Estudar em 375 px; corrigido para 4,73. Em 16/11, o botão ganhou contorno branco, porque o fundo dele era o mesmo da página. | `npm run test:e2e` (`@axe-core/playwright` 4.14) no job `e2e` do [run 44525558745](https://github.com/douglasabnovato/proffy/actions/runs/44525558745) da `master`, 19/11/2026: 3 passed |
| 9 | Segurança e conformidade | Riscos decididos | Parcial: alertas do Dependabot ligados, com 0 abertos, e `npm audit --omit=dev` com 0 vulnerabilidades; consultas parametrizadas, `helmet` com CSP e limite de escrita; desde 18/11, as fontes saem do próprio servidor e nenhuma página chama o Google Fonts (#42). O que segura o "Parcial" é só o banco com telefones: saiu do Git em 02/11, mas segue no histórico, à espera da decisão do responsável. | `gh api "repos/douglasabnovato/proffy/dependabot/alerts?state=open&per_page=100"`, 09/12/2026: 0 abertos; `npm audit` nos jobs `raiz` e `e2e` do [run 44525558745](https://github.com/douglasabnovato/proffy/actions/runs/44525558745), 19/11/2026: found 0 vulnerabilities; #28 |
| 10 | Entrega confiável | CI verde antes de entrar na principal | Atende: ruleset `principal-protegida` ativo na `master`, com PR obrigatório, sem force push nem exclusão, e o check `raiz` (testes de unidade e integração) obrigatório no merge; o workflow `CI` (jobs `raiz` e `e2e`) roda em PR e push para `master` e `developer/**`. O job `e2e` roda em todo PR, mas não é obrigatório no ruleset (opcional, com o responsável, #27). | `gh api repos/douglasabnovato/proffy/rules/branches/master`, 09/12/2026: `deletion`, `non_fast_forward`, `pull_request`, `required_status_checks` com `raiz` |
| 11 | Testes dos fluxos críticos | Testes automatizados no CI | Atende: 15 testes de unidade e integração (horários, busca com e sem dia, hora e preço, filtros inválidos, injeção SQL, cadastro, contato, migração, páginas de erro, limite de escrita, fontes sem terceiros) e 3 de tela no Chromium. | [run 44525558745](https://github.com/douglasabnovato/proffy/actions/runs/44525558745) da `master`, 19/11/2026: `raiz` com 15 de 15, `# skipped 0`, e `e2e` com 3 passed; `npm ci` e `npm test` locais no Windows, 07/12/2026: 15 de 15. Antes: [run 43797215558](https://github.com/douglasabnovato/proffy/actions/runs/43797215558) (PR #45), 16/11/2026: 13 de 13 e 3 passed |
| 12 | Documentação honesta | Qualquer pessoa roda o projeto | Atende: comandos do README conferidos com o `package.json` (`start`, `dev`, `test`, `test:e2e`); sem link publicado, porque o serviço ainda não existe. | README conferido com o `package.json`, 07/12/2026; `proffy-estudo.onrender.com` responde 404 em 07/12/2026 |

## Hipótese

Acreditamos que buscar só pela matéria, com dia, hora e preço opcionais, deixa o aluno achar um professor e abrir o contato em até 3 passos (escolher a matéria, filtrar, entrar em contato). Saberemos quando o teste de tela no CI fizer o cadastro, achar o professor em 3 passos e a inicial mostrar a conexão contada. Meta de estudo: praticar Node, SQLite e testes no navegador.

## Fora do MVP

Pagamento, agendamento, contas, avaliações e banco persistente.

## Neste ciclo (18/11/2026, na `master` em 19/11/2026 pelo PR #53)

Largura fixa de `h1`, `span` e `a` retirada do `main.css` (#34); fontes servidas pelo próprio servidor, sem o Google Fonts, e CSP só com `'self'` para estilos e fontes (#42); Express 5, `better-sqlite3` 13 e `express-rate-limit` 8, com teste do limite de escrita (#41); critério 10 reconferido pela API (#27).

## Histórico

- 09/12/2026: estado reconferido: 0 alertas abertos, ruleset igual, #34 e #41 fechadas em 07/12/2026. CI da `developer/sprint-2026-12-10` ([run 47819521087](https://github.com/douglasabnovato/proffy/actions/runs/47819521087), 07/12/2026, 09h23 de Brasília): 15 de 15 e 3 de ponta a ponta. Resumo igual: 9 de 10.
- 07/12/2026: README e MVP.md com o estado da `master` de 19/11/2026 (#54). As evidências passam ao run 44525558745 da `master` (15 de 15 e 3 passed). A nota de 06/11 sobre o `better-sqlite3` ficou marcada como superada. As #34 e #41 estão na `master` e esperam o responsável fechar. Resumo igual: 9 de 10.
- 18/11/2026: critério 10 passou de Parcial a Atende, porque o ruleset da `master` já exige o check `raiz` (conferido pela API às 19h59). Resumo: 8 → 9 de 10.
- Ciclo de 15/11/2026: teste de tela com Playwright e axe no CI, no modo claro (#33); contraste do botão Estudar em 375 px; filtro por preço máximo (#30); `render.yaml` com nome de serviço próprio e `docs/DEPLOY.md` refeito (#26).

- 16/11/2026: critério 9 reconferido depois que o responsável ligou os alertas do Dependabot: 0 abertos e 0 no audit de produção. Segue Parcial pelo banco no histórico (#28). Resumo igual: 8 de 10.

### 15/11/2026 (ciclo de 15/11/2026): 9 de 10

A revisão independente do PR #40 achou, em 16/11: o critério 10 em "Atende" sem os checks obrigatórios (volta a "Parcial"); um projeto "escuro" no Playwright que repetia o claro, porque o app não tem tema escuro (removido); esperas do teste que podiam passar na página antiga (agora esperam a URL); e o botão Estudar sem contorno sobre o fundo roxo (contorno branco).


### 09/11/2026 (ciclo de 07/11/2026): 9 de 10

Critérios 3 e 8 em "Atende" com o roteiro local `node proffy-fluxo.js` (09/11) e o critério 10 com a `master` protegida (10/11). Em 15/11/2026, 3 e 8 foram revistos para "Parcial", porque a régua pede o teste no navegador no CI (#33), e voltaram a "Atende" no mesmo ciclo com o job `e2e`.
### 06/11/2026 (ciclo de 03/11/2026)

> Revisto em 06/11/2026 (ciclo de 03/11/2026). Nível: **Estudo (N1)**. Os critérios 5 e 7 não se aplicam ao N1 e saem da conta. Testado no Windows, com Node 24; o app roda só no CI, porque o `better-sqlite3` não compila nesta máquina. **Superado em 18/11/2026:** o `better-sqlite3` 13 traz o binário pronto (#41), e em 07/12/2026 o `npm ci` e o `npm test` locais no Windows deram 15 de 15. Não houve teste com pessoas nem em aparelho real.

Finalizado: não. Falta o critério 3 (fluxo na tela, #29). Os critérios 9 (#28) e 10 (#27) dependem do responsável.

### Tabela de 06/11/2026: 7 de 10 aplicáveis atendidos

| # | Critério | Como verificar | Situação | Evidência e data |
|---|---|---|---|---|
| 1 | Problema e público claros | Dá para explicar em uma frase | Atende: quem dá aulas se cadastra, e quem estuda encontra professores. | README, 06/11/2026 |
| 2 | Hipótese a validar | Existe uma aposta escrita, com meta | Atende: proposta na seção 2; sem validação com pessoas. | Seção 2 |
| 3 | Fluxo principal completo | Uma pessoa conclui sem ajuda | Parcial: telas vistas no navegador em 02/11; o cadastro só é coberto pelos testes automáticos. | #29 |
| 4 | Escopo enxuto | O que não entra está registrado | Atende: seção 3. | 06/11/2026 |
| 5 | Medição de uso | A métrica principal é coletada | Não se aplica (N1). | Decisão 2 do processo |
| 6 | Falhas tratadas | Erro, vazio e carregamento têm resposta clara | Atende: dados inválidos dão 422 com mensagens; rota e aula inexistentes mostram a página de erro com 404; falha interna mostra 500 sem vazar o detalhe. | `tests/app.test.js` (9 testes), CI do #25, 06/11/2026 |
| 7 | Desempenho aceitável | LCP de até 2,5 s no celular | Não se aplica (N1). O endereço `proffy.onrender.com` serve o projeto de outra pessoa. | #26 |
| 8 | Acessibilidade básica | axe e teclado | Atende: axe sem violações em 3 telas e foco visível em todas as tabulações; sem rolagem em 375 px. | Ciclo de 02/11/2026 |
| 9 | Segurança e conformidade | Riscos decididos | Parcial: `npm audit --omit=dev` e Dependabot sem alertas abertos; o banco com telefones saiu do Git em 02/11, mas segue no histórico, à espera da decisão do responsável. | #28 |
| 10 | Entrega confiável | CI verde antes de entrar na principal | Parcial: CI roda em PR e push para `master` e `developer/**`, mas a `master` não tem proteção. | #27 |
| 11 | Testes dos fluxos críticos | Testes automatizados no CI | Atende: 9 testes (horários, busca, injeção SQL, cadastro, contato, migração, páginas de erro). | CI do #25 |
| 12 | Documentação honesta | O README ensina a rodar | Atende: comandos conferidos com o `package.json`; link de produção, que era de outro projeto, retirado; seção de estado e próximos passos. | README, 06/11/2026 |

#### Hipótese (proposta)

Praticar Node e SQLite: encontrar professor por matéria em até 3 passos.

#### Fora do MVP

Pagamento e agendamento.

#### Ciclo de 03/11/2026

CI nos PRs para `developer/**`; código antigo (`src/pages.js`, `src/database/`, `src/utils/`) e cópia do workflow em `ci/` removidos; teste da página de erro; link de outro projeto retirado do README; documentação e 6 issues (#26 a #31).
