# SLO de disponibilidade com Prometheus

**Laboratório de SRE.** Em vez de alertar a cada erro 500, este projeto alerta quando o serviço consome o orçamento de erro rápido demais em duas janelas ao mesmo tempo.

## Contrato do SLO

- **Meta de exemplo:** 99,9% em 30 dias. Orçamento: 0,1%.
- **SLI:** proporção de respostas que não são 5xx entre as requisições registradas no endpoint `/projeto-korp`. Exclui probes e não mede erros do proxy, falhas sem resposta ou latência; para produção, eu mediria o tráfego também no ponto de entrada do usuário.
- **Incidente rápido:** mais de 1,44% de 5xx nas janelas de 5 min e 1 h (14,4× o orçamento).
- **Degradação sustentada:** mais de 0,6% nas janelas de 30 min e 6 h (6× o orçamento). Exemplo de ticket, não uma política de plantão.
- **Pouco tráfego:** alertas usam piso de 1 requisição/s nos últimos 5 min para reduzir ruído. Tráfego zero não é prova de saúde; em ambiente real, eu usaria uma checagem externa separada.

As regras usam a métrica `http_requests_total` já exposta pela API Go. Não são habilitadas automaticamente no stack existente: este diretório é um laboratório isolado, com séries de teste fictícias e sem envio de notificações.

## Rodar os testes

Com `promtool` instalado, a partir de `slo/`:

```sh
promtool check rules rules.yml
promtool test rules rules.test.yml
```

Os cenários cobrem falha rápida, degradação sustentada, tráfego saudável sem série de 5xx, pico curto, baixa amostragem e tráfego zero.

## Runbook

1. Confirme o volume e a proporção de 5xx. Compare as duas janelas antes de classificar o incidente.
2. Veja se os erros coincidem com um deploy. Correlacione o status e a latência do proxy com os logs da API, sem assumir que a aplicação é a origem.
3. Se a versão nova elevou os erros e a reversão for segura, pause a mudança ou reverta. Meça recuperação pela taxa de 5xx, latência e estabilidade do tráfego; não pelo alerta sozinho.

**English summary:** Testable Prometheus rules for a 99.9% availability objective using multi-window burn rates, a low-traffic guard, and a short incident runbook. All test data is synthetic.

Referências: [Google SRE Workbook: alertas por SLO](https://sre.google/workbook/alerting-on-slos/) · [Testes de regras com promtool](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/).
