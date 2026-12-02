# Dashboard Editorial — Compras Públicas de TIC em Santos/SP (2024–2026)

Relatório de 3 páginas desenvolvido no **Power BI Desktop** (conectado à camada Gold `marts_pncp.fct_contratacoes` no BigQuery em modo **Import**), seguindo a estética de jornalismo de dados de *Our World in Data* e *The Pudding* e versionado em Git no formato aberto **`.pbip`** (JSON + TMDL).

> **Baixar versão em PDF:** [Clique aqui para baixar `pncp_santos_project.pdf`](pncp_santos_project.pdf?raw=true) · **Voltar ao projeto principal:** [`README.md`](../README.md)

---

## Painel 1 — Visão Geral (Esforço vs. Orçamento, Top 5 Órgãos e Sazonalidade)

![Painel 1 — Compras Públicas de TIC — Visão Geral](assets/p1_visao_geral.png)

- **Destaques:** `R$ 143,3 Mi` homologados em `247` processos válidos (`R$ 260,3 Mi` estimados; ticket médio `R$ 604,7 Mil`). Hardware concentra `54,3%` dos editais e apenas `11,2%` do orçamento, enquanto Serviços de TI puxam `43,2%` do valor. Consolidando por órgão, Prefeitura de Santos (`R$ 65 Mi`) e CODESP (`R$ 63 Mi`) concentram `89,5%` do gasto.

---

## Painel 2 — Economicidade, Deságio (Benchmark Não-TIC) e Auditoria de Extremos

![Painel 2 — Economicidade, Deságio e Funil de Homologação](assets/p2_economicidade_desagio.png)

- **Destaques:** `R$ 81,5 Mi` de economia acumulada (`36,26%` de deságio ponderado), `99` processos (`R$ 89,3 Mi` estimados) encerrados sem homologação e linha de benchmark da **Média Não-TIC (`33,9%`)** destacando superestimativas em Telecom/Redes (`42,0%`, com extremos acima de `90%`).

---

## Painel 3 — Competitividade, Contratação Direta e Radar de Dispensas (SRP)

![Painel 3 — Competitividade, Contratação Direta e SRP](assets/p3_competitividade_srp.png)

- **Destaques:** Apenas `7,89%` dos pregões utilizam Ata de Registro de Preços (SRP), `1` dispensa emergencial (`R$ 532,8 Mil`) superou `72` dispensas de baixo valor somadas (`R$ 424,0 Mil`), e o radar evidencia compras avulsas recorrentes de Hardware (`10` dispensas em 2025 na Prefeitura).

---

## Arquivos desta Pasta

| Arquivo / Pasta | Descrição |
| :--- | :--- |
| [`pncp_santos_project.pbip`](pncp_santos_project.pbip) | Projeto Power BI em formato aberto (`.Report` JSON + `.SemanticModel` TMDL com todas as medidas DAX). |
| [`pncp_theme.json`](pncp_theme.json) | Tema editorial customizado (paleta *Our World in Data* + hierarquia `Georgia` / `Segoe UI`). |
| [`pncp_santos_project.pdf`](pncp_santos_project.pdf?raw=true) | Exportação completa das 3 páginas em PDF (download direto). |
| [`assets/`](assets/) | Imagens PNG em alta definição das 3 páginas e o GIF animado [`dashboard_tour.gif`](assets/dashboard_tour.gif). |
