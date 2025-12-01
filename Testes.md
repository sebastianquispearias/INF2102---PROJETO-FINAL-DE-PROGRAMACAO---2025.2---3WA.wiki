O projeto inclui testes automatizados com `pytest` e testes manuais da interface em execução.

## Testes automatizados (`pytest`)

Os testes ficam no diretório:

- `tests/`

### Arquivos de teste

- `tests/test_data_loader.py`  
  Verifica se:
  - o arquivo `demo_fleet.csv` é lido corretamente;
  - a coluna `timestamp` é convertida para `datetime`;
  - existe uma coluna `vehicle_id` válida;
  - as colunas `NOx` e `O2` são numéricas;
  - são criadas colunas de latitude/longitude (quando há informações de posição).

- `tests/test_metrics.py`  
  Usa pequenos `DataFrames` artificiais para checar:
  - cálculo de média e mediana de NOx;
  - número de veículos;
  - número de registros;
  - fração de leituras acima de um limiar de NOx (base do ranking).

### Como executar os testes

No diretório do projeto:

```bash
# com ambiente virtual ativado, se estiver usando um
python -m pytest

Testes manuais da interface

Além dos testes automatizados, foram realizados testes manuais baseados nos requisitos funcionais, incluindo:

carregamento de um ou mais CSVs de telemetria;

aplicação de filtros de datas e veículos;

inspeção das abas de resumo, gráficos e ranking;

verificação da geração e download dos CSVs de ranking e métricas;

uso da aba de mapa temporal para acompanhar a trajetória de um veículo ao longo do tempo.

Esses testes ajudam a garantir que a interface se comporte como esperado em cenários típicos de uso.