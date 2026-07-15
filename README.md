# 🚢 Titanic Survival Analysis

Projeto desenvolvido para a disciplina de **Inteligência Artificial**, com foco em análise exploratória de dados (EDA) usando Python.

## 🎯 Objetivo

Analisar quais fatores (sexo, classe social, idade, tamanho da família) influenciaram a sobrevivência dos passageiros do Titanic, utilizando técnicas de Data Science.

## ❓ Perguntas analisadas

- Mulheres sobreviveram mais do que homens?
- A classe social influenciou a sobrevivência?
- Viajar sozinho impactou as chances de sobrevivência?

## 🔧 Pré-processamento

- Valores nulos em `Age` preenchidos com a mediana
- Valores nulos em `Embarked` preenchidos com o valor mais frequente
- Criação da variável `FamilySize` (SibSp + Parch + 1)
- Criação da variável `IsAlone` (1 se o passageiro estava sozinho a bordo)

## 📊 Principais resultados

| Fator | Taxa de sobrevivência |
|---|---|
| Mulheres | ~74% |
| Homens | ~19% |
| 1ª classe | ~63% |
| 2ª classe | ~47% |
| 3ª classe | ~24% |

**Conclusão:** o sexo foi o fator mais determinante na sobrevivência, refletindo a política de "mulheres e crianças primeiro", seguido pela classe social — passageiros de 1ª classe tinham acesso privilegiado aos botes salva-vidas.

## 🛠️ Tecnologias

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📁 Estrutura do repositório

```
Titanic-Analysis/
├── Base de dados/
│   └── train.csv
├── Notebook/
│   └── Trabalho final IA.ipynb
├── Relatorio/
│   └── Relatorio_Titanic.docx
├── requirements.txt
└── README.md
```

## ▶️ Como executar

```bash
git clone https://github.com/<seu-usuario>/Titanic-Analysis.git
cd Titanic-Analysis
pip install -r requirements.txt
jupyter notebook "Notebook/Trabalho final IA.ipynb"
```

## 📄 requirements.txt sugerido

```
pandas
numpy
matplotlib
seaborn
jupyter
```
