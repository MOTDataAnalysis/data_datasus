# Nexus Cardiometabólico — Study a thon Dasa Brasil 2026 · Precision Data

*English summary at the end.*

## O que é

Conjunto de dados preparado pela Precision Data para apoiar o **Study a thon Dasa Brasil — 1ª edição** (tema: saúde cardiovascular). Reúne o histórico de 2022 a 2025 de pacientes adultos da coorte **Nexus** (linkage determinístico entre os sistemas ambulatorial e hospitalar do SUS, a partir de dados públicos do DATASUS) com registros repetidos de doenças cardiometabólicas, mais os registros de peso e altura desses pacientes no SIA-AM.

São **registros reais desidentificados**, em nível de paciente. Contagens exatas, tamanhos e SHA-256 de cada arquivo estão em `manifest.json`. O download é restrito aos inscritos no evento, e o uso é regido por `LICENSE_pt-BR.md` / `LICENSE_en-US.md` (Termos de Uso de Dados v1.0): participação no evento, apresentação e publicação de resultados agregados, pesquisa e ensino sem fins comerciais; sem tentativa de reidentificação e sem redistribuição.

## Quem entra na coorte

Paciente da Nexus que, entre **01/01/2022 e 31/12/2025**:

1. tem **dois ou mais registros** com CID-10 **principal** em um dos grupos abaixo, o **primeiro e o último separados por 3 meses ou mais** (qualquer combinação de códigos dos grupos); e
2. tinha **18 anos ou mais** no primeiro desses registros.

Para quem entra, vem **todo** o histórico de 2022 a 2025 (não só os registros cardiometabólicos).

| Grupo | CID-10 |
|---|---|
| Diabetes mellitus | E10–E14 |
| Obesidade e outras formas de hiperalimentação | E65–E68 |
| Esteatose hepática não classificada em outra parte | K76.0 |
| Esteato-hepatite não alcoólica (NASH) | K75.8 |
| Síndrome dos ovários policísticos | E28.2 |
| Febre reumática aguda | I00–I02 |
| Doenças reumáticas crônicas do coração | I05–I09 |
| Doenças hipertensivas | I10–I15 |
| Doenças isquêmicas do coração | I20–I25 |
| Outras formas de doença do coração | I30–I52 |
| Doenças cerebrovasculares | I60–I69 |
| Doenças das artérias, das arteríolas e dos capilares | I70–I79 |
| Doenças das veias, dos vasos linfáticos e dos gânglios linfáticos | I80–I89 |
| Outros transtornos do aparelho circulatório | I95–I99 |

Quer uma definição mais estrita? A tabela `pacientes` traz três marcadores prontos: `criterio_mesmo_grupo` (os dois registros são do mesmo grupo), `criterio_mesma_categoria` (mesma categoria de três caracteres, ex.: I10) e `criterio_mesmo_codigo` (mesmo código completo).

## Arquivos

| Arquivo | Conteúdo | Grão |
|---|---|---|
| `pacientes.parquet` | Coorte: características do paciente, grupos de CID-10 no período e histórico cardiometabólico antes de 2022 | 1 linha por paciente |
| `eventos_2022.parquet` … `eventos_2025.parquet` | Todos os registros ambulatoriais e hospitalares do paciente no ano | 1 linha por registro da origem |
| `peso_altura.parquet` | Todos os registros de peso e altura do SIA-AM (APAC de medicamentos), de 2008 a 05/2026 | 1 linha por registro da origem |
| `manifest.json` | Versão, contagens, tamanhos, SHA-256, licença | — |

Parquet com compressão zstd. A chave entre as três tabelas é **`patient_id`**.

## Dicionário de dados

### `pacientes`

| Coluna | Tipo | Descrição |
|---|---|---|
| `patient_id` | inteiro | Identificador opaco do paciente (o mesmo nas três tabelas). Não corresponde a nenhum identificador de origem. |
| `sexo` | texto | Sexo registrado na Nexus. |
| `ano_nascimento` | inteiro | Ano de nascimento. |
| `idade_indice` | inteiro | Idade, em anos completos, no primeiro registro cardiometabólico do período. |
| `raca_cor` | texto | Raça/cor mais frequente nos registros do período. |
| `uf_residencia` | texto | UF de residência mais frequente nos registros do período. |
| `municipio_residencia_codigo` | texto | Código IBGE (6 dígitos) do município de residência mais frequente. |
| `municipio_residencia_nome` | texto | Nome desse município. |
| `dt_primeiro_evento_cardiometabolico` | data | Data do primeiro registro com CID-10 principal dos grupos, no período. |
| `dt_ultimo_evento_cardiometabolico` | data | Data do último registro com CID-10 principal dos grupos, no período. |
| `n_datas_evento_cardiometabolico` | inteiro | Número de datas distintas com registro cardiometabólico no período. |
| `n_registros_evento_cardiometabolico` | inteiro | Número de registros cardiometabólicos no período. |
| `criterio_mesmo_grupo` | lógico | Verdadeiro se há dois registros do **mesmo grupo** separados por 3 meses ou mais. |
| `criterio_mesma_categoria` | lógico | Idem, para a mesma categoria de três caracteres (ex.: E11). |
| `criterio_mesmo_codigo` | lógico | Idem, para o mesmo código completo (ex.: E119). |
| `teve_e10_e14` … `teve_i95_i99` | lógico | Um marcador por grupo da tabela acima: o paciente teve registro com CID-10 principal daquele grupo no período (`teve_k760`, `teve_k758` e `teve_e282` são os grupos de um código só). |
| `n_cid_cardiometabolicos_distintos_antes_2022` | inteiro | **Número de códigos CID-10 distintos dos grupos que o paciente teve antes de 2022** (diagnóstico principal ou secundário, desde 2012). Zero = sem registro cardiometabólico anterior na Nexus ("naive" no período). |
| `n_categorias_cardiometabolicas_distintas_antes_2022` | inteiro | O mesmo, contando categorias de três caracteres. |
| `n_grupos_cardiometabolicos_distintos_antes_2022` | inteiro | O mesmo, contando grupos (0 a 14). |
| `n_datas_evento_cardiometabolico_antes_2022` | inteiro | Número de datas distintas com registro cardiometabólico antes de 2022. |
| `ano_primeiro_evento_cardiometabolico_antes_2022` | inteiro | Ano do primeiro registro cardiometabólico antes de 2022 (vazio se não houve). |
| `ano_primeiro_registro_nexus` | inteiro | Ano do primeiro registro do paciente na Nexus, de qualquer diagnóstico (a Nexus começa em 2012). |

"Naive" aqui quer dizer **sem registro anterior nestes sistemas**, não necessariamente sem doença: quem foi diagnosticado e acompanhado só na atenção básica, ou fora do SUS, aparece com zero.

### `eventos_<ano>`

Colunas acrescentadas pela Precision Data:

| Coluna | Tipo | Descrição |
|---|---|---|
| `patient_id` | inteiro | Chave para `pacientes`. |
| `atendimento_id` | texto | Identificador opaco do documento de origem do registro. No SIH identifica a **internação** (AIH); nas bases de APAC, a APAC; no BPA individualizado, agrupa os registros do mesmo documento. Registros do mesmo documento têm o mesmo valor, e um valor nunca aparece em dois pacientes. |
| `grupo_cardiometabolico` | texto | Grupo de CID-10 do diagnóstico principal, quando ele é um dos 14 grupos do recorte (ex.: `I10-I15`); vazio nos demais registros. |
| `uf_residencia` | texto | UF de residência do paciente naquele registro (derivada do código do município). |

Colunas da Nexus, como na origem. **Uma internação ocupa várias linhas** (uma por ato ou serviço, em média mais de vinte): para contar internações, conte `atendimento_id` distintos com `base = 'sih_sp'`.

| Coluna | Descrição |
|---|---|
| `base` | Sistema de origem do registro: `sih_sp` (internações, SIH), `sia_bi` (BPA individualizado), `sia_am` (APAC de medicamentos), `sia_aq` (quimioterapia), `sia_ar` (radioterapia), `sia_at` (tratamento dialítico), `sia_ad` (laudos diversos), `sia_ac` (confecção de fístula), `sia_ab` (cirurgia bariátrica). |
| `dt_atend` | Data do atendimento. No SIH é a data da internação (a mesma em todas as linhas da internação); **no SIA é sempre o dia 1 do mês de competência**. |
| `dt_saida_inter` | Data de saída da internação (só SIH). |
| `ano_proc` | Ano de processamento do registro. |
| `proc_id`, `nm_proc_id`, `nm_subgrupo_proc_id`, `nm_grupo_proc_id` | Procedimento do registro (código SIGTAP) e sua hierarquia. No SIH cada linha é um ato ou serviço da internação, e este é o procedimento daquele ato. |
| `sp_procrea`, `nm_sp_procrea`, `nm_subgrupo_sp_procrea`, `nm_grupo_sp_procrea` | Procedimento principal da internação (um por AIH) e sua hierarquia. Só SIH. |
| `espec_leito`, `qt_diarias`, `qt_diarias_uti`, `val_tot_internacao` | Especialidade do leito, diárias, diárias de UTI e valor total da internação. Só SIH, e **repetidos em todas as linhas da mesma internação** — não some linha a linha. |
| `morte` | Saída por óbito na internação: `Com óbito` / `Sem óbito`. Só SIH. |
| `qt_apres`, `vl_apres` | Quantidade e valor apresentados no registro. Vêm como texto; o valor traz casas decimais de ponto flutuante (ex.: `207.60000610351562`) — converta e arredonde. |
| `cidpri`, `nm_cidpri`, `nm_grupo_cidpri`, `nm_cap_cidpri` | Diagnóstico principal (CID-10, sem ponto) com nome, grupo e capítulo. |
| `cidsec`, `nm_cidsec`, `nm_grupo_cidsec`, `nm_cap_cidsec` | Diagnóstico secundário. **Não traz informação de 2022 em diante** nesta versão da Nexus: vem vazio no SIA e `0000` no SIH. |
| `nu_idade` | Idade do paciente no registro, em anos inteiros. `999` = idade não informada na origem. |
| `nm_sexo`, `nm_racacor` | Sexo e raça/cor informados no registro. |
| `munpac`, `nm_munpac` | Município de residência do paciente no registro (código IBGE de 6 dígitos e nome). |
| `nm_cboprof` | Ocupação (CBO) do profissional que realizou o atendimento. Não identifica a pessoa. |
| `coduni`, `nm_fantasia_instituicao`, `nm_razao_social_instituicao`, `nm_municipio_instituicao`, `nm_estado_instituicao`, `nm_regiao_instituicao` | Estabelecimento de saúde (código CNES) e sua localização. |
| `cnpj_fornecedor`, `razao_social_fornecedor`, `nome_fantasia_fornecedor`, `nat_juridica_forncecedor`, `cnae_fiscal_fornecedor`, `municipio_fornecedor`, `uf_fornecedor` | Fornecedor (pessoa jurídica) informado em atos da internação, quando há. Só SIH, em cerca de 4% das linhas. |
| `AQ_MED01` … `AQ_MED10` | Medicamentos informados na APAC de quimioterapia (só `sia_aq`, quando preenchidos). |

### `peso_altura`

| Coluna | Tipo | Descrição |
|---|---|---|
| `patient_id` | inteiro | Chave para `pacientes`. |
| `competencia` | data | Mês de competência da APAC (dia 1 do mês). É a **data do atendimento** no SIA-AM. |
| `dt_inicio_validade`, `dt_fim_validade` | data | Início e fim da validade da APAC. |
| `am_peso` | texto | Peso informado, **como veio da origem** (em geral quilogramas, três dígitos). |
| `am_altura` | texto | Altura informada, **como veio da origem** (em geral centímetros, três dígitos). |

O IMC **não** é calculado de propósito: peso e altura têm valores ausentes, zeros, unidades trocadas e repetições de um mês para o outro, e precisam de tratamento antes de qualquer análise. Nem todo paciente da coorte tem registro no SIA-AM, e a tabela inclui anos fora do período da coorte.

## Desidentificação aplicada

- Sem CNS, CEP, data de nascimento completa ou número da AIH/APAC. O paciente é identificado só por `patient_id`.
- Do nascimento fica o ano; a idade de cada registro vem em anos inteiros.
- Sem identificação do profissional de saúde (CNS, nome, CRM, município e UF do profissional).
- Datas dos atendimentos, município de residência e estabelecimento são mantidos como na fonte pública.

## Limitações que precisam aparecer no seu trabalho

- A Nexus reúne pacientes com registros identificáveis no SIA de alta complexidade (APAC, BPA individualizado) e no SIH. **Não é a população brasileira nem todos os usuários do SUS**: a atenção básica e a maior parte da produção ambulatorial consolidada não estão aqui. Hipertensão e diabetes acompanhadas só na atenção básica aparecem pouco.
- O diagnóstico é o que foi registrado para faturar o atendimento; ausência de CID não é ausência de doença.
- No SIA a data é mensal (dia 1 da competência). Use meses, não dias, para medir intervalos ambulatoriais.
- Há valores inválidos herdados da origem (por exemplo, idade `999` ou acima de 110 anos, e ano de nascimento de 1899). Trate-os como faria com qualquer dado administrativo.
- Divulgue só resultados agregados e suprima células com menos de 10 pessoas (Termos, cláusula 4.2).

## Como carregar

### Python (DuckDB)

```python
import duckdb
con = duckdb.connect("studyathon.duckdb")
con.execute("CREATE OR REPLACE TABLE pacientes AS SELECT * FROM read_parquet('pacientes.parquet')")
con.execute("CREATE OR REPLACE TABLE eventos AS SELECT * FROM read_parquet('eventos_*.parquet')")
con.execute("CREATE OR REPLACE TABLE peso_altura AS SELECT * FROM read_parquet('peso_altura.parquet')")

# pacientes por grupo cardiometabólico
print(con.sql("""
    SELECT grupo_cardiometabolico, count(DISTINCT patient_id) AS pacientes
    FROM eventos WHERE grupo_cardiometabolico IS NOT NULL GROUP BY 1 ORDER BY 2 DESC
"""))

# quem não tinha registro cardiometabólico antes de 2022
print(con.sql("""
    SELECT n_cid_cardiometabolicos_distintos_antes_2022 = 0 AS sem_registro_anterior, count(*) AS pacientes
    FROM pacientes GROUP BY 1
"""))
```

### R (arrow + dplyr)

```r
library(arrow); library(dplyr)
pacientes <- read_parquet("pacientes.parquet")
eventos <- open_dataset(list.files(pattern = "^eventos_.*\\.parquet$"))
eventos |> filter(!is.na(grupo_cardiometabolico)) |>
  distinct(patient_id, grupo_cardiometabolico) |> count(grupo_cardiometabolico) |> collect()
```

### Conferir a integridade

```bash
sha256sum *.parquet   # compare com manifest.json → tables.<tabela>.sha256
```

## Como citar

> Dados: Nexus Cardiometabólico — Study a thon Dasa Brasil 2026, Precision Data, versão <versão>, sob Termos de Uso de Dados v1.0.
>
> Oliveira JCB, Sarmento TTR, Rocha DMUP, et al. *Nexus: A Deterministic Linkage Framework for Constructing Longitudinal Real-World Data in Brazil's Public Health System.* Pharmacoepidemiology and Drug Safety. 2026;35(6):e70391. https://doi.org/10.1002/pds.70391

Dúvidas sobre os dados: `support@precisiondata.com.br`.

---

## English summary

Dataset prepared by Precision Data to support the **Dasa Brazil Study a thon — 1st edition** (theme: cardiovascular health). It contains the 2022–2025 history of adult patients from the **Nexus** cohort (deterministic linkage of the SUS outpatient and inpatient systems, built from public DATASUS data) who have repeated cardiometabolic disease records, plus their weight and height records from SIA-AM. Records are **real and de-identified**.

**Cohort rule.** Nexus patients with two or more records carrying a **primary** ICD-10 code from the groups listed above between 2022-01-01 and 2025-12-31, the first and the last **at least 3 months apart**, aged **18 or older** at the first one. For those included, the **whole** 2022–2025 history is provided. Stricter definitions are available as flags in `pacientes` (`criterio_mesmo_grupo`, `criterio_mesma_categoria`, `criterio_mesmo_codigo`).

**Files.** `pacientes.parquet` (one row per patient; includes `n_cid_cardiometabolicos_distintos_antes_2022`, the number of distinct cardiometabolic ICD-10 codes recorded before 2022 — zero means no earlier record in Nexus); `eventos_2022…2025.parquet` (every outpatient and inpatient record in the year, source columns kept); `peso_altura.parquet` (all weight and height records from SIA-AM, 2008 to 05/2026, as they came from the source — BMI is deliberately not computed). The join key is **`patient_id`**, an opaque identifier.

**Reading the events.** One hospital admission spans several rows (one per act or service): count distinct `atendimento_id` with `base = 'sih_sp'` to count admissions, and do not sum `val_tot_internacao` row by row (it repeats on every row of the admission). The secondary diagnosis (`cidsec`) carries no information from 2022 on.

**De-identification.** No health card number, postal code, full date of birth or encounter number; birth year only; age in whole years; no health professional identification. Encounter dates, city of residence and facility are kept as in the public source.

**Limitations to state in your work.** Nexus covers patients with identifiable records in high-complexity outpatient care and hospital admissions — not the Brazilian population nor all SUS users; primary care is not included. Diagnoses are billing diagnoses. Outpatient dates are monthly (day 1 of the reference month). Disclose aggregated results only and suppress cells with fewer than 10 people.

Column names and values are in Portuguese; the data dictionary above applies. Use is governed by `LICENSE_en-US.md` (Data Use Terms v1.0).
