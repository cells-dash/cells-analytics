# Handoff — codar no painel da Cells

Para quem entra de fora (agência, freela, novo dev). Leia inteiro antes de escrever uma linha.
O prompt pronto para colar no seu Claude Code / Cursor está no final.

---

## 1. O que é

Painel de analytics B2C da Cells, no ar em `https://dash.sinteseia.com.br` (protegido por senha).

**Node 20 puro. Sem framework, sem build, sem bundler.** Quatro arquivos importam:

| Arquivo | Linhas | O que faz |
|---|---|---|
| `queries.js` | 342 | as **25 queries**. Leem só views da camada semântica (`core.*`, `commerce.*`, `creator.*`). Zero SQL de negócio novo aqui. |
| `server.js` | 350 | carrega as 25 em paralelo (3 trabalhadores), cacheia `CACHE_MIN` minutos, injeta o JSON no lugar de `__DATA__` e serve o HTML **só com cookie de sessão** (a checagem é server-side: sem senha o HTML não sai). |
| `template.html` | 1.808 | CSS + HTML + todo o front num arquivo. As telas são as chaves de `PGS` (~linha 637). `const D=__DATA__` (~linha 159) é o dado. |
| `smoke.js` | 198 | o gate. Ver §5. |

`agente.js` + `responder-fila.sh` são o widget "pergunte à Cells" (fila no Postgres, sem API key). Não precisa mexer.

## 2. Rodar na sua máquina

```bash
git clone https://github.com/sintese-ia/cells-analytics.git
cd cells-analytics && npm install
SENHA=qualquercoisa DATABASE_URL='postgresql://...' node server.js   # localhost:3000
```

Sem `DATABASE_URL` o processo **não morre**: serve a tela de senha e marca modo degradado. Dá para trabalhar layout assim, mas não número.

**O banco só responde na rede interna do EasePanel** (`bancodados:5432`). Da sua máquina não alcança. Qual dos três caminhos você tem está no §7 — pergunte antes de começar, não descubra tentando.

## 3. Onde codar uma tela nova

1. **chave em `PGS`** (`template.html` ~637): `minhatela:{t:'Nome na navegação',ic:'<path SVG>'}`
2. **função de render** que devolve string de HTML, chamada pelo roteador (~1728)
3. **dado novo?** uma chave em `queries.js` lendo uma **view existente**. Se a view não existe, você escreve o `.sql` e **manda para o Gabriel aplicar** — você não tem DDL e não vai ter.

Helpers que já existem e devem ser reusados: `R$()` `R0()` `IN()` `PC()` `RT()` `DT()` (formatação pt-BR), `TB(cols,rows,tot)` (tabela), `CD()` (cartão), `chartRSR()` / `chartStack()` (gráficos), `agg()` / `serie()` (agregação com os filtros da barra).

## 4. As sete regras duras

Cada uma já custou um incidente registrado. Quebrar qualquer uma reprova o PR.

1. **Métrica muda na view, nunca no app.** Nenhuma constante de negócio no template. O CAC de amostra ficou cravado em `R$ 9,32` por meses — ~14× menor que o real.
2. **A ausência de meta nunca decide qual PERÍODO aparece.** Em 17/11/2026 o painel inteiro renderizou **outubro** no dia 17 de novembro, porque a linha escolhia o último mês *com meta cadastrada* e novembro não tinha meta. Meta é anotação sobre o período; período é fato do calendário.
3. **`margem` em `vw_app_pedido` é margem ANTES do frete.** Margem de contribuição = `margem − frete_real + total_shipping`. Usar `margem` crua como "lucro" infla por ~7×.
4. **Nunca somar tabela `*_raw` sem agrupar por `grao`.** `ads.google_ads_raw` guarda `campanha` **e** `ad_group` no mesmo período: a soma ingênua infla 68%. Divergência que é exatamente 2× é grão repetido, não arredondamento.
5. **Inner join derruba universo calado.** `vw_margem_pedido` lê só `commerce.orders_enriched` e **perde o WooCommerce**. Para dinheiro total: `core.vw_app_pedido`.
6. **Dado ruim se anuncia.** Banco fora → serve cache com header `x-cells-degradado: 1` e marca o bloco furado. Sem cache → tela de erro explícita. **Nunca** número velho ou errado sem aviso.
7. **As views são lentas e o `SET jit = off` é obrigatório** (`pool.on('connect')`). Carga completa ~2min contra produção (`tempo` 49s, `dias` 41s). Concorrência 3 é calibrada, não chutada: com 6 a `dias` estoura o `statement_timeout`. Não aumentar.

## 5. Gate — obrigatório antes de qualquer deploy

```bash
node smoke.js --offline    # todas as views vazias. É o que o CI roda em todo PR.
node smoke.js              # com dado real. OBRIGATÓRIO antes de mexer em qualquer NÚMERO.
```

O gate faz três coisas que o `node --check` não faz:

1. valida a sintaxe do `<script>` **dentro** do HTML — em 30/07/2026 o painel subiu com `SyntaxError` e serviu página em branco;
2. renderiza as 9 telas em 16–27 cenários de filtro, incluindo os que devolvem conjunto vazio;
3. rejeita `undefined`, `NaN`, `Infinity` e `[object Object]` no HTML gerado.

## 6. Deploy

`Dockerfile` → serviço no EasePanel (`easypanel.sinteseia.com.br`), domínio `dash.sinteseia.com.br`.
**Push em `main` não dispara deploy** (observado em 17/11/2026: o commit `da49ba5` foi para o GitHub e o serviço continuou na imagem antiga — o rebuild foi manual). Quem tem acesso ao EasePanel clica Rebuild.

Variáveis: `DATABASE_URL`, `SENHA`, `CACHE_MIN` (10), `PORT` (3000), `CARGA_CONC` (3).

## 7. Acesso ao dado — escolher UM antes de começar

| | Como | Vê número real | Expõe PII de cliente |
|---|---|---|---|
| **A. Serviço de staging** (recomendado) | um segundo app no EasePanel apontado para a sua branch, em `dev.dash.sinteseia.com.br`. Você empurra a branch, alguém clica Rebuild, você vê o resultado. | sim | não sai credencial nenhuma |
| **B. Offline** | `node smoke.js --offline` + `node server.js` sem banco | não | não |
| **C. Papel read-only + túnel** | role no Postgres com `select` nas views do painel | sim | **sim** — e-mails de cliente em `core.vw_assinatura_sumiu` e `commerce.orders_enriched` |

**C exige NDA e decisão do Gabriel.** Não existe caminho "dado real sem PII": o painel é construído sobre dado de pedido. Se você precisa de C, peça — não tente abrir porta.

## 8. O que você NÃO faz

- **Não aplica SQL/DDL no banco.** Escreve o `.sql`, manda para o Gabriel, ele aplica.
- **Não commita sem `git diff`.** A árvore local recebe trabalho de outras pessoas/salas; já apareceu `queries.js` e um bloco inteiro de `template.html` que não eram de quem estava commitando.
- **Não mexe no `main` direto.** Branch + PR, com o gate como check obrigatório.
- Não troca o visual sem pedido: o painel é escuro e denso de propósito. Referência visual em `refs/`.

---

## 9. Prompt pronto para colar

> Você vai codar no painel de analytics da Cells: `https://github.com/sintese-ia/cells-analytics`.
>
> **Leia `HANDOFF-AGENCIA.md` inteiro antes de escrever qualquer linha** — ele tem a arquitetura, as sete regras duras e o gate. Depois leia `README.md`, `queries.js` e os comentários do `server.js`: os comentários do repositório não são decoração, são o registro de incidentes (cada um explica um número que já saiu errado).
>
> Stack: Node 20, sem framework e sem build. `queries.js` (25 SQL sobre views `core.*`) → `server.js` (carga paralela + cache + injeção em `__DATA__`) → `template.html` (1.808 linhas, CSS+HTML+front num arquivo; telas são chaves de `PGS`).
>
> Regras que reprovam o PR se quebradas: métrica muda na view e nunca no app; nenhuma constante de negócio no template; ausência de meta nunca decide qual período é exibido; `margem` é antes do frete; não somar tabela `*_raw` sem agrupar por `grao`; dinheiro total sai de `core.vw_app_pedido` (as outras views perdem o WooCommerce); dado degradado tem que se anunciar.
>
> Antes de abrir PR: `node smoke.js --offline` tem que passar. Se você tocou em qualquer número, `node smoke.js` contra o banco real também. Você não aplica SQL no banco — se precisar de view nova, entrega o `.sql`.
>
> **Tarefa.** Reorganizar o painel em três seções, nesta ordem:
>
> 1. **DADOS GERAIS** — faturamento e margem de contribuição.
> 2. **CANAL** — por canal: faturamento, gasto, ROAS, CAC, CPS, taxa de conversão; e uma visão de jornada com sessões → view_product → carrinho → checkout → payment_info → compra. Os canais são: Meta CV direta · Meta amostras · Meta leads-formulário · Google Ads · Comunidade (influenciador e famoso, separados) · CellsClinic · CRM e-mail · CRM WhatsApp · Eventos (UTM) · Academias/promotora.
> 3. **JORNADA DE OFERTAS** — por oferta: margem de contribuição por sessão, ARPU (R$/sessão), taxa de conversão, ticket médio e margem de contribuição total. Dividida em três jornadas: **primeira compra** (amostra · assinatura com desconto · CRM 1 caixa + 1 garrafa), **compra única** (3 caixas + garrafa · kits progressivos · compre 2 leve 3) e **assinante** (mensal 2 caixas com brindes no tempo · trimestral 6 caixas).
>
> Só colocar no ar o que **tem dado**. Métrica sem fonte na camada semântica não entra com número estimado: entra como bloco vazio nomeado, dizendo qual view falta. Se a conta exigir uma view que não existe, entregue o `.sql` em vez de calcular no front.

---

Dúvida de infraestrutura, acesso ou número: pergunte antes. O repositório documenta a pegadinha; o que ele não documenta, ninguém adivinhou ainda.
