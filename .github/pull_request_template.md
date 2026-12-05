## O que muda

<!-- uma frase. Se mudou NUMERO, dizer qual e de onde ele vem agora. -->

## Gate

- [ ] `node smoke.js --offline` passou
- [ ] mexi em número? então `node smoke.js` contra o banco real também passou
- [ ] se não mexi em número, marquei acima e escrevi aqui o porquê

## As sete regras (HANDOFF-AGENCIA.md §4)

- [ ] nenhuma constante de negócio nova no `template.html` — métrica mora na view
- [ ] nenhum período de exibição derivado de meta cadastrada
- [ ] `margem` tratada como **antes do frete**
- [ ] nenhuma soma de tabela `*_raw` sem agrupar por `grao`
- [ ] dinheiro total saindo de `core.vw_app_pedido` (não de view que perde o WooCommerce)
- [ ] dado degradado continua se anunciando (header e bloco furado intactos)
- [ ] não aumentei a concorrência da carga nem removi o `SET jit = off`

## SQL

- [ ] não apliquei nada no banco. Se precisa de view nova, o `.sql` está anexado neste PR para o Gabriel aplicar.
