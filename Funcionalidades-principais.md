Esta página resume as funcionalidades disponíveis na aplicação **Fleet NOx EDA** do ponto de vista do usuário.

## Carregamento de arquivos CSV

- Upload de um ou mais arquivos `.csv` na barra lateral.
- Combinação dos arquivos em um único conjunto de dados.
- Padronização básica das colunas principais:
  - `timestamp` (convertido para `datetime`);
  - `vehicle_id` (derivado de `vehicle_id`, `vehicle_name` ou `vehicle_number`);
  - `NOx` e `O2` (convertidos para numérico);
  - `latitude` e `longitude` (a partir de `position` ou preenchidos com `NaN`).

Na aba **Resumo** são mostradas métricas globais sobre o conjunto carregado e filtrado.

## Filtros por período e veículos

Na barra lateral, é possível:

- escolher um intervalo de datas (respeitando os limites dos dados carregados);
- selecionar um subconjunto de veículos.

Todos os gráficos e métricas passam a considerar apenas o subconjunto filtrado.

## Visualizações exploratórias

As abas principais da área central incluem:

- **Resumo** – média e mediana de NOx, número de veículos, número de registros e outras métricas simples;
- **Histograma** – distribuição dos valores de NOx em faixas;
- **Boxplot** – comparação dos valores de NOx entre veículos, usando diagramas de caixa;
- **Série temporal** – evolução de NOx ao longo do tempo;
- **Média por veículo** – NOx médio por veículo da frota;
- **Média por hora** – NOx médio por hora do dia (0–23).

Essas abas permitem alternar rapidamente entre diferentes perspectivas sobre os mesmos dados filtrados.

## Ranking de veículos

Na aba **Ranking**, o usuário:

1. Define um limiar de NOx na barra lateral.  
2. Visualiza, para cada veículo:
   - média e mediana de NOx;
   - fração de leituras acima do limiar.

Os veículos são ordenados por essa fração, do maior para o menor.  
A aba inclui botões para download dos resultados em CSV.

## Mapa temporal

Na aba **Mapa temporal**, é possível:

- selecionar um veículo específico;
- ajustar uma janela de tempo deslizante (posição e tamanho);
- acompanhar, em mapa, apenas os pontos da janela escolhida.

O ponto mais recente é destacado, e os `tooltips` mostram:
- identificador do veículo,
- valor de NOx,
- horário da leitura.

Essa visualização ajuda a relacionar trechos do percurso com níveis de NOx observados.
