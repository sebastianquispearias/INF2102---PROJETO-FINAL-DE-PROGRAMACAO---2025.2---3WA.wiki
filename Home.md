# Fleet NOx EDA

Este projeto faz parte da disciplina INF2102 – Projeto Final de Programação (PUC-Rio, 2025.2) e implementa uma ferramenta simples para explorar dados de emissões de NOx em frotas de veículos a partir de arquivos CSV de telemetria.

A aplicação roda localmente em Python/Streamlit e permite carregar arquivos, aplicar filtros básicos e visualizar gráficos e mapas de forma interativa.

---

## Objetivo do projeto

O foco é oferecer uma ferramenta pequena, reutilizável e fácil de entender, que permita:

- carregar um ou mais arquivos CSV com dados de telemetria;
- padronizar colunas principais (timestamp, identificador de veículo, NOx, O₂, posição);
- aplicar filtros por intervalo de datas e por subconjunto de veículos;
- gerar gráficos simples (histograma, boxplot, séries temporais, médias por veículo e por hora do dia);
- calcular um ranking de veículos em função de um limiar de NOx escolhido pelo usuário;
- visualizar a trajetória de um veículo em um mapa temporal.

A ideia é que o código sirva tanto para este trabalho quanto como base para experimentos e extensões futuras.

---

## Tecnologias usadas

- **Linguagem:** Python 3.12  
- **Interface web:** [Streamlit](https://streamlit.io/)  
- **Manipulação de dados:** `pandas`  
- **Gráficos interativos:** `plotly`  
- **Mapas:** `pydeck`  
- **Testes automatizados:** `pytest`  

A lista completa de dependências está no arquivo `requirements.txt` do repositório.

---

## Organização geral do projeto

A estrutura principal do código é:

- `app.py` – ponto de entrada da aplicação Streamlit; define a barra lateral, abas, layout e botões de download;
- `src/data_loader.py` – leitura do CSV e padronização de colunas (timestamp, vehicle_id, NOx, O₂, latitude, longitude);
- `src/filters.py` – funções para aplicar filtros de datas e de veículos;
- `src/metrics.py` – cálculo de métricas globais e ranking de veículos;
- `src/plots.py` – criação dos gráficos interativos usados nas abas;
- `sample_data/demo_fleet.csv` – arquivo de exemplo para testes locais;
- `tests/` – testes automatizados com `pytest` para carga de dados e métricas.

A arquitetura segue três camadas: dados, lógica de negócio e apresentação.

---

## Por onde começar

Se você quiser rodar a aplicação localmente ou entender um pouco mais da organização do código, veja:

- [[Instalação e execução]]
- [[Arquitetura e organização do código]]
- [[Funcionalidades principais]]
- [[Testes]]
