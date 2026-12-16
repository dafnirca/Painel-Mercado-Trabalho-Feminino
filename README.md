# Painel do Mercado de Trabalho Feminino no Brasil

Aplicação interativa em Streamlit para explorar a participação e a remuneração de mulheres e homens com base nos vínculos formais da RAIS. O painel permite comparar estados, regiões, setores econômicos, faixas etárias e raça/cor.

**Acesse o painel publicado:** [mercado-de-trabalho-feminino-no-brasil.streamlit.app](https://mercado-de-trabalho-feminino-no-brasil.streamlit.app/)

![Tela inicial do Painel do Mercado de Trabalho Feminino no Brasil](images/painel.png)

## Executar o painel

O repositório inclui o dataset processado e os arquivos geográficos necessários. Para abrir o painel localmente:

```bash
python -m venv .venv
```

No Windows:

```powershell
.venv\Scripts\Activate.ps1
```

No macOS ou Linux:

```bash
source .venv/bin/activate
```

Instale as dependências e inicie a aplicação:

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Dados e atualização

O painel lê `data/processed/rais_consolidado.parquet`. O snapshot incluído cobre o Brasil de 2020 a 2025. Para atualizar ou gerar outro recorte, execute o pipeline a partir da raiz do repositório.

A etapa de extração consulta a tabela de microdados da RAIS na [Base dos Dados](https://basedosdados.org) por meio do BigQuery. É necessário configurar credenciais e acesso de faturamento do Google Cloud. O projeto de faturamento usado pela consulta está definido em `src/01_ingest.py`.

Instale também as dependências do pipeline:

```bash
pip install -r requirements-pipeline.txt
```

Exemplo para gerar novamente o período de 2020 a 2025:

```bash
python src/01_ingest.py --ano-inicio 2020 --ano-fim 2025
python src/02_transform.py --input data/raw/rais_agregado_BR_2020_2025.parquet
python src/03_consolidate.py
```

O arquivo final será gravado em `data/processed/rais_consolidado.parquet`, caminho esperado pela aplicação. A consolidação reúne os arquivos `rais_agregado_*.parquet` existentes em `data/processed/`; ao misturar recortes de estados ou períodos, verifique antes se eles não sobrepõem os mesmos dados.

Para consultar apenas alguns estados, informe as siglas na extração, por exemplo `--ufs RS,SP,BA`. O script `src/00_check_schema.py` é opcional e consulta os nomes e tipos de colunas disponíveis na tabela da RAIS.

## Estrutura do projeto

```text
app.py                              Aplicação Streamlit
src/00_check_schema.py              Consulta auxiliar do esquema da RAIS
src/01_ingest.py                    Extração e agregação no BigQuery
src/02_transform.py                 Validação e classificação dos setores
src/03_consolidate.py               Consolidação do dataset processado
data/raw/                           Extrações agregadas
data/processed/                     Dataset consumido pelo painel
data/geo/brazil_states.geojson       Geometria dos estados para o mapa
data/mappings/setor_amigavel.csv     Mapeamento de 87 divisões CNAE em categorias amigáveis
```

## Navegação e leitura dos resultados

A navegação no topo apresenta a tela inicial e cinco perspectivas analíticas. Os filtros da barra lateral valem para todas as telas; selecionar um estado no mapa também define o estado em foco.

| Tela | Conteúdo principal |
|---|---|
| Início | Objetivo, fonte, instruções e limitações dos dados |
| Panorama | Indicadores gerais, mapa, evolução e setores em destaque |
| Onde estão | Distribuição e concentração por setor e estado |
| Quanto ganham | Remuneração e diferenças salariais por setor, estado e período |
| Perfil | Recortes por idade e raça/cor |
| Comparar setores | Comparação tabular e download dos dados filtrados |

O painel separa o **ano de referência**, usado nas análises de retrato, do **período da evolução**, usado nos gráficos temporais. As remunerações são médias ponderadas pela quantidade de vínculos representados em cada grupo.

## Fonte e limitações

Os dados vêm dos microdados de vínculos da RAIS, disponibilizados pela [Base dos Dados](https://basedosdados.org), tabela `basedosdados.br_me_rais.microdados_vinculos`. A extração é agregada por ano, estado, sexo, faixa etária, raça/cor, setor e faixa salarial; o painel não contém registros individuais.

A análise geográfica está disponível por estado, não por município. O recorte considera vínculos formais registrados na RAIS e não representa todo o mercado de trabalho. Os valores e classificações devem ser interpretados considerando a cobertura e as categorias informadas pela fonte.
