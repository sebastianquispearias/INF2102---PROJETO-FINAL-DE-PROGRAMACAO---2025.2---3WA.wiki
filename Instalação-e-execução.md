## Instalação e execução

Esta página descreve como preparar o ambiente e rodar a aplicação **Fleet NOx EDA** em modo local.

### Pré-requisitos

- Python 3.12 instalado  
- Acesso a um terminal (PowerShell, CMD, bash etc.)  
- Navegador web atualizado (Chrome, Firefox ou equivalente)  

### Clonar o repositório

No terminal, execute:

    git clone https://github.com/sebastianquispearias/INF2102---PROJETO-FINAL-DE-PROGRAMACAO---2025.2---3WA.git
    cd INF2102---PROJETO-FINAL-DE-PROGRAMACAO---2025.2---3WA

### Instalar dependências

Ainda no diretório do projeto:

    pip install -r requirements.txt

Se preferir usar ambiente virtual:

    python -m venv .venv

Ativar no Windows (PowerShell):

    .venv\Scripts\Activate.ps1

Ativar no Linux/macOS (bash):

    source .venv/bin/activate

Depois da ativação, instale as dependências:

    pip install -r requirements.txt

### Executar a aplicação

No mesmo diretório do projeto:

    streamlit run app.py

O Streamlit mostrará, no terminal, um endereço local (por exemplo, `http://localhost:8501`).  
Abra esse endereço no navegador para acessar a interface da aplicação.

### Dados de exemplo

O repositório inclui um arquivo de exemplo em:

    sample_data/demo_fleet.csv

Ele pode ser usado para testar a aplicação mesmo sem dados reais de frota.
