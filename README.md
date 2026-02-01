# 📊 Dashboard de Salários na Área de Dados

![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

Dashboard interativo para análise de salários na área de dados, construído com Streamlit e Plotly. Este projeto permite explorar tendências salariais, distribuições e comparações entre diferentes países, cargos e níveis de experiência.

## 🚀 Funcionalidades

- **📈 KPIs Principais**: Salário médio, máximo, total de registros e cargo mais frequente
- **🔍 Filtros Interativos**: 
  - Por ano (2020-2024)
  - Por senioridade (Júnior, Pleno, Sênior, etc.)
  - Por tipo de contrato (CLT, PJ, etc.)
  - Por tamanho da empresa (Pequena, Média, Grande)
- **📊 Gráficos Interativos**:
  - Top 10 cargos por salário médio (barras horizontais)
  - Distribuição de salários (histograma)
  - Proporção de tipos de trabalho (presencial/remoto) em gráfico de pizza
  - Mapa mundial de salários de Data Scientists por país
- **📋 Tabela de Dados**: Visualização completa dos dados filtrados

## 🛠️ Tecnologias Utilizadas

- **Python 3.8+**
- **Streamlit** - Framework para aplicações web interativas
- **Pandas** - Manipulação e análise de dados
- **Plotly Express** - Criação de gráficos interativos
- **PyCountry** - Conversão de códigos de países (ISO-2 para ISO-3)

## 📁 Estrutura do Projeto

```
dashboard_salarios/
│
├── app.py                    # Código principal da aplicação Streamlit
├── requirements.txt          # Dependências do projeto
├── README.md                 # Este arquivo
└── dados-imersao-final.csv   # Dataset (carregado via URL)
```

## ⚙️ Instalação e Execução

### 1. Clonar o repositório
```bash
git clone https://github.com/seu-usuario/dashboard_salarios.git
cd dashboard_salarios
```

### 2. Criar ambiente virtual (opcional, mas recomendado)
```bash
python -m venv venv
# No Windows:
venv\Scripts\activate
# No Linux/Mac:
source venv/bin/activate
```

### 3. Instalar dependências
```bash
pip install -r requirements.txt
```

### 4. Executar a aplicação
```bash
streamlit run app.py
```

A aplicação será aberta automaticamente no navegador em `http://localhost:8501`.

## 📦 Dependências

Crie um arquivo `requirements.txt` com:

```txt
streamlit==1.28.1
pandas==2.1.4
plotly==5.18.0
pycountry==23.12.11
```

Ou instale diretamente:
```bash
pip install streamlit pandas plotly pycountry
```

## 🔗 Fonte dos Dados

Os dados são carregados diretamente de:
```
https://raw.githubusercontent.com/vqrca/dashboard_salarios_dados/refs/heads/main/dados-imersao-final.csv
```

O dataset contém informações sobre:
- Salários em USD
- Cargos na área de dados
- Países de residência
- Níveis de senioridade
- Tipo de contrato
- Tamanho da empresa
- Modalidade de trabalho (presencial/remoto/híbrido)

## 🎯 Como Usar

1. **Ajuste os filtros** na barra lateral para refinar sua análise
2. **Observe os KPIs** que são atualizados automaticamente
3. **Interaja com os gráficos**:
   - Passe o mouse sobre os gráficos para ver detalhes
   - Use zoom no mapa mundial
   - Clique nas legendas para filtrar visualmente
4. **Explore a tabela** completa com todos os dados filtrados

## 📸 Screenshots

*(Adicione screenshots da sua aplicação aqui)*

## 🔮 Melhorias Futuras

- [ ] Adicionar gráfico de evolução temporal dos salários
- [ ] Incluir análise por gênero (se disponível nos dados)
- [ ] Adicionar exportação de dados filtrados (CSV/Excel)
- [ ] Implementar dark mode
- [ ] Adicionar cache para melhor performance
- [ ] Criar análise de skills mais demandadas

## 🤝 Contribuição

Contribuições são bem-vindas! Siga estes passos:

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👥 Autores

- **Alura** - [https://github.com/seu-usuario](https://github.com/alura/)

## 🙏 Agradecimentos

- Dataset fornecido pela comunidade de dados
- Streamlit pela excelente ferramenta de visualização
- Plotly pelos gráficos interativos

---

⭐ Se este projeto foi útil para você, deixe uma estrela no repositório!

## 🐛 Reportar Problemas

Encontrou um bug? Abra uma [issue](https://github.com/seu-usuario/dashboard_salarios/issues) no GitHub.# Imers-o-python-Alura
