## Arquitetura e organização do código

A aplicação segue uma arquitetura simples em três camadas: **dados**, **lógica de negócio** e **apresentação**. O objetivo é separar leitura/preparação dos dados, cálculos e visualizações, deixando o código mais fácil de entender e modificar.

### Estrutura de pastas

- `app.py`  
  Ponto de entrada da aplicação em Streamlit. Define a barra lateral de filtros, organiza as abas (resumo, histogramas, boxplots, séries temporais, médias, ranking, mapa) e chama as funções dos módulos em `src/`.

- `src/data_loader.py`  
  Função `load_csv` para ler arquivos CSV de telemetria e convertê-los para um formato interno padronizado:  
  - converte `timestamp` para `datetime`;  
  - cria/normaliza a coluna `vehicle_id`;  
  - garante tipos numéricos para `NOx` e `O2`;  
  - extrai `latitude` e `longitude` a partir da coluna `position` (quando existir);  
  - descarta linhas sem `timestamp` ou `NOx` válido.

- `src/filters.py`  
  Funções para aplicar filtros de intervalo de datas e subconjunto de veículos sobre o `DataFrame` principal. Esses filtros são usados de forma consistente em todas as abas da interface.

- `src/metrics.py`  
  Funções para calcular:  
  - métricas globais (média, mediana de NOx, número de veículos, número de registros);  
  - agregações por veículo e por hora do dia;  
  - ranking de veículos com base em um limiar de NOx definido pelo usuário.

- `src/plots.py`  
  Funções que recebem os dados já filtrados e calculados e geram os gráficos interativos com Plotly (histogramas, boxplots, séries temporais, barras por veículo, barras por hora do dia).

- `sample_data/demo_fleet.csv`  
  Arquivo CSV de exemplo com dados de telemetria. Serve para testar a aplicação sem depender de dados reais.

- `tests/test_data_loader.py`  
  Testes automatizados para o módulo `data_loader.py`. Verificam leitura do CSV de exemplo, conversão de `timestamp`, criação/normalização de `vehicle_id` e tipos de `NOx` e `O2`.

- `tests/test_metrics.py`  
  Testes automatizados para o módulo `metrics.py`, usando pequenos `DataFrames` artificiais. Conferem o cálculo de médias, medianas, contagens e fração de leituras acima de um limiar.

- `requirements.txt`  
  Lista de dependências necessárias para instalar e executar o projeto (Streamlit, pandas, Plotly, PyDeck, pytest, etc.).

### Camadas lógicas

- **Camada de dados**  
  - leitura e padronização dos CSVs em `src/data_loader.py`;  
  - arquivo de exemplo em `sample_data/demo_fleet.csv`.

- **Camada de lógica de negócio**  
  - filtros em `src/filters.py`;  
  - métricas e ranking em `src/metrics.py`.

- **Camada de apresentação**  
  - organização da interface e das abas em `app.py`;  
  - gráficos interativos em `src/plots.py`.

### Fluxo básico de execução

1. O usuário faz upload de um ou mais arquivos CSV na interface (`app.py`).  
2. Os arquivos são carregados e padronizados por `load_csv` (`src/data_loader.py`).  
3. Os filtros escolhidos na barra lateral são aplicados (`src/filters.py`).  
4. Sobre os dados filtrados, são calculadas métricas globais e por veículo/hora (`src/metrics.py`).  
5. Os resultados são exibidos em tabelas e gráficos interativos (`src/plots.py`), organizados nas abas da aplicação.
