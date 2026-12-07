# Análise univariada — variáveis numéricas da tabela `pacientes`

Gerado em 2026-12-05 16:19 por `scripts/univariate_pacientes.py`. Fonte: `interim/pacientes_int.parquet` (booleanos convertidos para 0/1). Coorte: 519,015 pacientes.

> **Exploratória.** Não é análise confirmatória nem parte do protocolo.

Versão interativa (gráficos com tooltip, tabelas e modo escuro): [univariate_pacientes.html](univariate_pacientes.html).

**Como ler**
- As variáveis de `pacientes` resumem **todo o período 2022–2025**: servem para descrever a coorte, não como covariáveis de base numa análise com data índice (vazamento temporal).
- Proporções são **na coorte**, não prevalência populacional. A coorte exige ≥2 registros a ≥3 meses, o que já seleciona pacientes com mais contato com o SUS.
- Ausência de registro ≠ ausência de doença; `*_antes_2022` = zero significa sem registro anterior nestes sistemas.
- **Privacidade:** mínimo e máximo não são exibidos (são valores de uma única pessoa); usam-se p1 e p99. Contagens de 1 a 9 aparecem como `<10`, com supressão complementar nas tabelas de faixas.
- Quantis por interpolação (`quantile_cont`), como na auditoria (seção B).

## 1. Variáveis contínuas e de contagem — resumo

| variavel | n_validos | pct_ausente | media | dp | p1 | p5 | p25 | p50 | p75 | p95 | p99 | assimetria | curtose | pct_zeros |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ano_nascimento | 519,015 | 0 | 1,960.72 | 13.91 | 1,934 | 1,941 | 1,951 | 1,959 | 1,968 | 1,988 | 2,001 | 0.70 | 0.54 | 0 |
| idade_indice | 519,015 | 0 | 61.86 | 13.92 | 21 | 34 | 55 | 64 | 71 | 82 | 88 | -0.73 | 0.60 | 0 |
| n_datas_evento_cardiometabolico | 519,015 | 0 | 9.10 | 9.49 | 2 | 2 | 3 | 6 | 12 | 31 | 45 | 2.06 | 4.08 | 0 |
| n_registros_evento_cardiometabolico | 519,015 | 0 | 27.43 | 42.89 | 2 | 2 | 6 | 13 | 35 | 94 | 182 | 8.76 | 206.50 | 0 |
| n_cid_cardiometabolicos_distintos_antes_2022 | 519,015 | 0 | 0.66 | 1.19 | 0 | 0 | 0 | 0 | 1 | 3 | 5 | 2.59 | 9.45 | 65.00 |
| n_categorias_cardiometabolicas_distintas_antes_2022 | 519,015 | 0 | 0.60 | 1.04 | 0 | 0 | 0 | 0 | 1 | 3 | 4 | 2.30 | 6.78 | 65.00 |
| n_grupos_cardiometabolicos_distintos_antes_2022 | 519,015 | 0 | 0.49 | 0.78 | 0 | 0 | 0 | 0 | 1 | 2 | 3 | 1.80 | 3.56 | 65.00 |
| n_datas_evento_cardiometabolico_antes_2022 | 519,015 | 0 | 1.85 | 5.29 | 0 | 0 | 0 | 0 | 1 | 10 | 28 | 5.82 | 51.34 | 65.00 |
| ano_primeiro_evento_cardiometabolico_antes_2022 | 181,642 | 65.00 | 2,017.78 | 2.76 | 2,012 | 2,012 | 2,016 | 2,018 | 2,020 | 2,021 | 2,021 | -0.60 | -0.75 | 0 |
| ano_primeiro_registro_nexus | 519,015 | 0 | 2,017.10 | 3.40 | 2,012 | 2,012 | 2,014 | 2,017 | 2,020 | 2,023 | 2,024 | 0.34 | -0.83 | 0 |
| n_grupos_cardiometabolicos_2022_2025 | 519,015 | 0 | 1.53 | 0.73 | 1 | 1 | 1 | 1 | 2 | 3 | 4 | 1.45 | 2.60 | 0 |

`pct_ausente`: % da coorte sem valor. `pct_zeros`: % de zeros entre os valores válidos. Assimetria e curtose (excesso) amostrais.

### Definições

| variável | descrição |
|---|---|
| `ano_nascimento` | Ano de nascimento |
| `idade_indice` | Idade no primeiro registro cardiometabólico de 2022–2025 |
| `n_datas_evento_cardiometabolico` | Nº de datas com registro cardiometabólico em 2022–2025 (no SIA, a data é o mês de competência) |
| `n_registros_evento_cardiometabolico` | Nº de registros com CID principal de um dos 14 grupos em 2022–2025 |
| `n_cid_cardiometabolicos_distintos_antes_2022` | Nº de códigos CID-10 distintos dos 14 grupos em registros de 2012–2021 |
| `n_categorias_cardiometabolicas_distintas_antes_2022` | Nº de categorias CID-10 (3 caracteres) distintas dos 14 grupos em 2012–2021 |
| `n_grupos_cardiometabolicos_distintos_antes_2022` | Nº de grupos cardiometabólicos distintos em 2012–2021 |
| `n_datas_evento_cardiometabolico_antes_2022` | Nº de datas com registro cardiometabólico em 2012–2021 |
| `ano_primeiro_evento_cardiometabolico_antes_2022` | Ano do primeiro registro cardiometabólico em 2012–2021 (vazio = sem registro anterior) |
| `ano_primeiro_registro_nexus` | Ano do primeiro registro de qualquer tipo na Nexus (desde 2012) |
| `n_grupos_cardiometabolicos_2022_2025` | DERIVADA: soma dos 14 marcadores teve_* (nº de grupos com registro em 2022–2025) |

## 2. Distribuição por faixas

![Distribuições](figures/univariate_distribuicoes.png)

### `ano_nascimento`

| faixa | n | pct |
|---|---|---|
| <1930 | 1,009 | 0.19 |
| 1930–1939 | 18,520 | 3.57 |
| 1940–1949 | 85,076 | 16.39 |
| 1950–1959 | 163,017 | 31.41 |
| 1960–1969 | 135,597 | 26.13 |
| 1970–1979 | 63,796 | 12.29 |
| 1980–1989 | 28,591 | 5.51 |
| 1990–1999 | 16,265 | 3.13 |
| 2000–2009 | 7,144 | 1.38 |

### `idade_indice`

| faixa | n | pct |
|---|---|---|
| 18–29 | 17,592 | 3.39 |
| 30–39 | 21,225 | 4.09 |
| 40–49 | 47,986 | 9.25 |
| 50–59 | 103,362 | 19.92 |
| 60–69 | 170,803 | 32.91 |
| 70–79 | 119,879 | 23.10 |
| 80–89 | 34,843 | 6.71 |
| ≥90 | 3,325 | 0.64 |

### `n_datas_evento_cardiometabolico`

| faixa | n | pct |
|---|---|---|
| 2 | 102,235 | 19.70 |
| 3 | 67,144 | 12.94 |
| 4 | 50,045 | 9.64 |
| 5 | 33,792 | 6.51 |
| 6–10 | 124,710 | 24.03 |
| 11–20 | 83,502 | 16.09 |
| 21–50 | 57,533 | 11.09 |
| ≥51 | 54 | 0.01 |

### `n_registros_evento_cardiometabolico`

| faixa | n | pct |
|---|---|---|
| 2 | 32,031 | 6.17 |
| 3 | 32,351 | 6.23 |
| 4 | 27,669 | 5.33 |
| 5 | 23,306 | 4.49 |
| 6–10 | 107,731 | 20.76 |
| 11–20 | 97,136 | 18.72 |
| 21–50 | 120,181 | 23.16 |
| 51–100 | 56,128 | 10.81 |
| ≥101 | 22,482 | 4.33 |

### `n_cid_cardiometabolicos_distintos_antes_2022`

| faixa | n | pct |
|---|---|---|
| 0 | 337,373 | 65.00 |
| 1 | 97,745 | 18.83 |
| 2 | 42,959 | 8.28 |
| 3 | 21,152 | 4.08 |
| 4 | 10,445 | 2.01 |
| 5–9 | 9,157 | 1.76 |
| ≥10 | 184 | 0.04 |

### `n_categorias_cardiometabolicas_distintas_antes_2022`

| faixa | n | pct |
|---|---|---|
| 0 | 337,373 | 65.00 |
| 1 | 105,136 | 20.26 |
| 2 | 43,898 | 8.46 |
| 3 | 19,275 | 3.71 |
| 4 | 8,309 | 1.60 |
| 5–9 | 4,994 | 0.96 |
| ≥10 | 30 | 0.01 |

### `n_grupos_cardiometabolicos_distintos_antes_2022`

| faixa | n | pct |
|---|---|---|
| 0 | 337,373 | 65.00 |
| 1 | 126,830 | 24.44 |
| 2 | 40,671 | 7.84 |
| 3 | 11,335 | 2.18 |
| ≥4 | 2,806 | 0.54 |

### `n_datas_evento_cardiometabolico_antes_2022`

| faixa | n | pct |
|---|---|---|
| 0 | 337,373 | 65.00 |
| 1 | 64,323 | 12.39 |
| 2 | 32,465 | 6.26 |
| 3–5 | 40,224 | 7.75 |
| 6–10 | 19,905 | 3.84 |
| 11–20 | 14,414 | 2.78 |
| 21–50 | 9,753 | 1.88 |
| ≥51 | 558 | 0.11 |

### `ano_primeiro_evento_cardiometabolico_antes_2022`

| faixa | n | pct |
|---|---|---|
| 2012 | 10,649 | 2.05 |
| 2013 | 8,330 | 1.60 |
| 2014 | 9,856 | 1.90 |
| 2015 | 12,144 | 2.34 |
| 2016 | 14,333 | 2.76 |
| 2017 | 17,657 | 3.40 |
| 2018 | 19,215 | 3.70 |
| 2019 | 27,576 | 5.31 |
| 2020 | 24,625 | 4.74 |
| 2021 | 37,257 | 7.18 |
| ausente | 337,373 | 65.00 |

### `ano_primeiro_registro_nexus`

| faixa | n | pct |
|---|---|---|
| 2012 | 48,712 | 9.39 |
| 2013 | 31,056 | 5.98 |
| 2014 | 54,482 | 10.50 |
| 2015 | 58,671 | 11.30 |
| 2016 | 56,980 | 10.98 |
| 2017 | 53,779 | 10.36 |
| 2018 | 43,688 | 8.42 |
| 2019 | 38,680 | 7.45 |
| 2020 | 28,544 | 5.50 |
| 2021 | 32,274 | 6.22 |
| 2022 | 31,313 | 6.03 |
| 2023 | 22,501 | 4.34 |
| 2024 | 14,591 | 2.81 |
| 2025 | 3,744 | 0.72 |

### `n_grupos_cardiometabolicos_2022_2025`

| faixa | n | pct |
|---|---|---|
| 1 | 302,118 | 58.21 |
| 2 | 167,495 | 32.27 |
| 3 | 40,410 | 7.79 |
| 4 | 7,527 | 1.45 |
| ≥5 | 1,465 | 0.28 |

`pct` = % da coorte inteira (inclui a linha `ausente`, quando houver).

## 3. Variáveis binárias (0/1)

![Binárias](figures/univariate_binarias.png)

| variavel | descricao | n_1 | n_0 | pct | ic95_inf | ic95_sup |
|---|---|---|---|---|---|---|
| teve_e10_e14 | E10–E14 Diabetes mellitus | 208,338 | 310,677 | 40.141 | 40.008 | 40.274 |
| teve_e65_e68 | E65–E68 Obesidade e outras hiperalimentações | 6,309 | 512,706 | 1.216 | 1.186 | 1.246 |
| teve_k760 | K76.0 Esteatose hepática | 1,968 | 517,047 | 0.379 | 0.363 | 0.396 |
| teve_k758 | K75.8 Esteato-hepatite não alcoólica (NASH) | 45 | 518,970 | 0.009 | 0.006 | 0.012 |
| teve_e282 | E28.2 Síndrome dos ovários policísticos | 99 | 518,916 | 0.019 | 0.016 | 0.023 |
| teve_i00_i02 | I00–I02 Febre reumática aguda | 971 | 518,044 | 0.187 | 0.176 | 0.199 |
| teve_i05_i09 | I05–I09 Doenças reumáticas crônicas do coração | 7,434 | 511,581 | 1.432 | 1.400 | 1.465 |
| teve_i10_i15 | I10–I15 Doenças hipertensivas | 98,219 | 420,796 | 18.924 | 18.818 | 19.031 |
| teve_i20_i25 | I20–I25 Doenças isquêmicas do coração | 166,680 | 352,335 | 32.115 | 31.988 | 32.242 |
| teve_i30_i52 | I30–I52 Outras formas de doença do coração | 150,613 | 368,402 | 29.019 | 28.896 | 29.143 |
| teve_i60_i69 | I60–I69 Doenças cerebrovasculares | 57,102 | 461,913 | 11.002 | 10.917 | 11.087 |
| teve_i70_i79 | I70–I79 Doenças das artérias, arteríolas e capilares | 27,990 | 491,025 | 5.393 | 5.332 | 5.455 |
| teve_i80_i89 | I80–I89 Doenças das veias e vasos linfáticos | 63,963 | 455,052 | 12.324 | 12.235 | 12.414 |
| teve_i95_i99 | I95–I99 Outros transtornos do aparelho circulatório | 6,345 | 512,670 | 1.223 | 1.193 | 1.253 |
| criterio_mesmo_grupo | Critério estrito: 2 registros do mesmo grupo a ≥3 meses | 446,180 | 72,835 | 85.967 | 85.872 | 86.061 |
| criterio_mesma_categoria | Critério estrito: 2 registros da mesma categoria a ≥3 meses | 412,294 | 106,721 | 79.438 | 79.328 | 79.548 |
| criterio_mesmo_codigo | Critério estrito: 2 registros do mesmo código a ≥3 meses | 390,184 | 128,831 | 75.178 | 75.060 | 75.295 |

`pct` = % com valor 1; IC 95% de Wilson. Com n tão grande o IC é estreito: ele mede só o erro aleatório, não os vieses de seleção e de registro da coorte.

---
Fonte dos dados: Precision Data, base Nexus Cardiometabólico (linkage SIH/SUS × SIA/SUS, DATASUS), versão 2026.11; Oliveira et al., Pharmacoepidemiol Drug Saf 2026;35(6):e70391.
