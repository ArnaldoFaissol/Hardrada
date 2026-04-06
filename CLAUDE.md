# CLAUDE.md — Hardrada Commodity Intelligence Platform

## Contexto do Projeto

Este repositório contém o código da Hardrada Commodity Intelligence Platform, um sistema de monitoramento e inteligência de preços de commodities energéticas e de carbono, desenvolvido para otimizar decisões comerciais de venda em tempo real.

## Stack Tecnológica

- Frontend: React (hooks), CSS-in-JS inline styles
- Backend: Python (FastAPI ou Flask), Apache Airflow
- Banco de Dados: PostgreSQL + TimescaleDB (séries temporais)
- BI: Power BI Pro
- Cloud: AWS (EC2 + RDS + S3) ou Azure equivalente
- Orquestração: Apache Airflow com DAGs programadas

## Arquitetura em 4 Camadas

### Camada 1 — Ingestão de Dados
- ANP Scraper (CSV semanal: diesel S10, GLP, BPF)
- CCEE PLD Feed (PLD horário por submercado)
- BCR/CORC Tracker (CDR.fyi + Puro.earth)
- Commodities Internacionais (Yahoo Finance, BCB PTAX)
- Biochar/Carbon Black (IBI + Fastmarkets + Alibaba)
- B3 Energia/Câmbio (futuros)

### Camada 2 — ETL e Normalização
- Apache Airflow (12 DAGs: 6 diárias, 3 semanais, 2 horárias, 1 mensal)
- Data Quality Engine (Great Expectations, Z-score maior que 3sigma)
- Normalização de unidades (R$/ton, R$/litro, US$/bbl, R$/MWh)
- Time Series Store (PostgreSQL + TimescaleDB, 5 anos granular)

### Camada 3 — Analytics e Decision Engine
- Moving Average Engine (MA7, MA30, MA90 + Bollinger Bands + RSI)
- Alert Generator (regras configuráveis por produto)
- Spread Calculator (BPF vs Diesel, CORC vs VCU vs CBio, Syngas vs GLP)
- Seasonal Decomposition (STL — sazonalidade por produto)

### Camada 4 — Visualização e Alertas
- Power BI Dashboard (3 dashboards: Executivo, Operacional, Analítico)
- Alert Distribution (WhatsApp Business API, e-mail digest 7h, Slack, push)
- TOTVS Protheus Integration (floor prices em propostas comerciais)
- Relatório Mensal PDF (Python + LaTeX, auto-gerado)

## Produtos Monitorados

| Produto | Preço Ref. | Fonte Primária | Frequência |
|---|---|---|---|
| Bio-Óleo (BPF) | R$ 2.500/m³ | ANP dados.gov.br | Semanal |
| Eletricidade (PLD) | R$ 85/MWh | CCEE dadosabertos.ccee.org.br | Horária |
| BCR/CORCs | US$ 164/tCO2e | CDR.fyi | Diária |
| USD/BRL (PTAX) | R$ 5.15 | BCB olinda.bcb.gov.br | Diária |
| Brent Crude | US$ 78/bbl | Yahoo Finance (yfinance) | Diária |
| Carbon Black | R$ 4.200/ton | Fastmarkets + Alibaba | Semanal |
| Biochar | R$ 1.500/ton | IBI Market Survey | Mensal |
| Biometano | R$ 3.00/m³ | ANP regulado | Mensal |
| GLP (Polo Gesseiro) | R$ 5.80/kg | ANP Levantamento Semanal | Semanal |
| Diesel S10 | R$ 5.83/L | ANP Preços por Posto | Semanal |

## Regras de Decisão Comercial

- BPF SELL: Preço spot maior que MA30 + 1sigma → Acelerar vendas clientes industriais raio 200km
- BPF HOLD: Preço spot menor que MA30 - 1sigma → Acumular tanques 200m³/SPE, redirecionar syngas
- CORC SELL Forward: Preço maior que US$150/tCO2e → Forward contract 12-24 meses compradores institucionais
- CORC HOLD: Preço menor que US$120/tCO2e → Não vender spot, acumular créditos
- PLD VENDER EXCEDENTE: PLD maior que R$200/MWh → Maximizar geração syngas, venda CCEE spot
- PLD AUTOPRODUÇÃO: PLD menor que R$100/MWh → Consumir internamente, reduzir exposição spot
- Biochar VENDA PREMIUM: Preço local maior que R$2.000/ton → Priorizar produto físico sobre CORC
- Spread BPF/Diesel menor que 0.70 calórico → Marketing agressivo para clientes de diesel
- Syngas vs GLP: GLP maior que R$5.50/kg → Proposta Polo Gesseiro (economia 50%+)

## Plano de Implementação — 4 Sprints (12 semanas)

- Sprint 1 (sem 1-3): Fundação — infra cloud, scrapers ANP/CCEE/BCB, PostgreSQL + Airflow
- Sprint 2 (sem 4-6): Feeds Core — CORC, Yahoo Finance, biochar, normalização, spreads
- Sprint 3 (sem 7-9): Analytics e Dashboard — MA/Bollinger, alertas, Power BI, WhatsApp
- Sprint 4 (sem 10-12): Integração e Go-Live — TOTVS, backtesting 24 meses, UAT, treinamento

## Orçamento

- Setup (12 semanas): ~R$ 185.000
- Operação mensal (pós go-live): ~R$ 15.000/mês
- ROI estimado: R$ 2-5M/ano com melhor timing de vendas
- Payback: 2-3 meses de operação

## Paleta de Cores

NAVY="#0D1B2A", TEAL="#1B998B", GOLD="#E8C547", DARK="#0A1628"
CARD="#111D2E", BORDER="#1E3048", TEXT="#C8D6E5", WHITE="#F0F4F8"
RED="#E53E3E", GREEN="#38A169", BLUE="#3182CE"

## Instruções para o Claude Code

1. Sempre respeitar a paleta de cores definida acima
2. Manter a arquitetura em 4 camadas para novos módulos
3. Usar React com hooks (useState, useEffect); sem Redux por enquanto
4. Implementar com dados mock antes de conectar às APIs reais
5. Componentizar progressivamente conforme o código cresce
6. Nomenclatura em português para variáveis de negócio, inglês para funções técnicas
7. Floor prices são invioláveis — nunca sugerir preço abaixo dos floors
8. Alertas são event-driven — usar WebSockets ou SSE, não polling

## Estrutura de Arquivos

/src
  /components (architecture, actionPlan, dataFeeds, decisionEngine, budget)
  /data (archLayers.js, actionPlan.js, dataFeeds.js, decisionRules.js, budget.js)
  /hooks (usePricing.js, useAlerts.js)
  /utils (converters.js, formatters.js)
  App.jsx, main.jsx
