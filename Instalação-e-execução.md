Esta página descreve como preparar o ambiente e rodar a aplicação Fleet NOx EDA em modo local.

Pré-requisitos

-Python 3.12 instalado

-Acesso a um terminal (PowerShell, CMD, bash etc.)

-Navegador web atualizado (Chrome, Firefox ou equivalente)

Clonar o repositório

No terminal, execute:

git clone https://github.com/sebastianquispearias/INF2102---PROJETO-FINAL-DE-PROGRAMACAO---2025.2---3WA.git

cd INF2102---PROJETO-FINAL-DE-PROGRAMACAO---2025.2---3WA

Instalar dependências

Com o ambiente virtual ativado (se você usar um) e já dentro da pasta do projeto, execute:

pip install -r requirements.txt

Executar a aplicação

Ainda no mesmo diretório, execute:

streamlit run app.py

O Streamlit mostrará, no terminal, um endereço local (por exemplo, http://localhost:8501/
).
Abra esse endereço no navegador para acessar a interface da aplicação.

Dados de exemplo

O repositório inclui um arquivo de exemplo em:

sample_data/demo_fleet.csv

Ele pode ser usado para testar a aplicação mesmo sem dados reais de frota.