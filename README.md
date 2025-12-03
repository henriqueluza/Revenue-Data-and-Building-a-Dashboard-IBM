# 📈 Extração e Visualização de Dados de Ações

Este projeto demonstra como extrair e visualizar dados de ações usando Python, focando nas empresas **Tesla (TSLA)** e **GameStop (GME)**.

## 📋 Descrição

O projeto realiza as seguintes tarefas:

1. **Extração de dados de ações** usando a biblioteca `yfinance`
2. **Web Scraping** para obter dados de receita das empresas
3. **Visualização** dos dados históricos de preço e receita através de gráficos

## 🛠️ Tecnologias Utilizadas

- **Python 3.12**
- **yfinance** - Extração de dados financeiros do Yahoo Finance
- **pandas** - Manipulação e análise de dados
- **BeautifulSoup4** - Web scraping
- **Matplotlib** - Criação de gráficos
- **requests** - Requisições HTTP

## 📁 Estrutura do Projeto

```
.
├── Revenue Data and Building a Dashboard(1).ipynb  # Notebook principal
├── README.md                                        # Este arquivo
├── venv/                                            # Ambiente virtual Python
└── .venv/                                           # Ambiente virtual alternativo
```

## 🚀 Como Executar

### 1. Clone o repositório

```bash
git clone https://github.com/henriqueluza/ibm-first-jupyter-notebook.git
cd ibm-first-jupyter-notebook
```

### 2. Crie e ative o ambiente virtual

```bash
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# ou
.\venv\Scripts\activate   # Windows
```

### 3. Instale as dependências

```bash
pip install yfinance pandas requests beautifulsoup4 matplotlib nbformat ipykernel
```

### 4. Registre o kernel do Jupyter (opcional)

```bash
python -m ipykernel install --user --name=projeto-acoes --display-name="Python (Projeto Ações)"
```

### 5. Abra o notebook

Abra o arquivo `Revenue Data and Building a Dashboard(1).ipynb` no VS Code ou Jupyter Notebook e selecione o kernel "Python (Projeto Ações)".

## 📊 Conteúdo do Notebook

| Seção | Descrição |
|-------|-----------|
| **Questão 1** | Extração de dados de ações da Tesla usando yfinance |
| **Questão 2** | Web scraping para dados de receita da Tesla |
| **Questão 3** | Extração de dados de ações da GameStop usando yfinance |
| **Questão 4** | Web scraping para dados de receita da GameStop |
| **Questão 5** | Visualização do gráfico de ações da Tesla |
| **Questão 6** | Visualização do gráfico de ações da GameStop |

## 📸 Exemplos de Saída

Os gráficos gerados mostram:
- **Preço histórico das ações** (até junho de 2021)
- **Receita histórica** das empresas

## 👤 Autor

**Henrique Luza**

## 📄 Licença

Este projeto foi desenvolvido como parte do curso IBM Data Science Professional Certificate.

---

⭐ Se este projeto foi útil, considere dar uma estrela no repositório!
