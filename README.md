\# Probability \& Normal Distribution Fundamentals



This script serves as a practical guide for calculating probabilities using the \*\*Normal Distribution\*\* (Gaussian Bell Curve) in Python.



\## 📋 Script Workflow:



\### 1. Data Generation

\- Creates a synthetic dataset following a normal distribution pattern based on a specific \*\*Mean\*\* and \*\*Standard Deviation\*\*.



\### 2. Visualization (The Bell Curve)

\- Uses `seaborn` and `matplotlib` to plot the distribution graph, allowing visual inspection of where the data is concentrated.



\### 3. Probability Calculations (The Core)

Uses the `scipy.stats` library (`norm.cdf`) to calculate exact probabilities for real-world scenarios:

\- \*\*P(X < k):\*\* Probability of a value being \*less\* than a specific number.

\- \*\*P(X > k):\*\* Probability of a value being \*greater\* than a specific number (1 - CDF).

\- \*\*P(a < X < b):\*\* Probability of a value falling \*between\* two numbers (Interval).



\### 4. Real World Application

\- Answering questions like: "What is the probability of a customer spending more than $500.00?" or "What is the risk of production falling below 1000 units?".



---



\# Fundamentos de Probabilidade e Distribuição Normal



Este script serve como um guia prático para calcular probabilidades usando a \*\*Distribuição Normal\*\* (Curva de Sino / Gaussiana) no Python.



\## 📋 O que este script executa:



\### 1. Geração de Dados

\- Cria uma base de dados sintética que segue o padrão da distribuição normal, baseada em uma \*\*Média\*\* e um \*\*Desvio Padrão\*\* definidos.



\### 2. Visualização (Curva de Sino)

\- Usa `seaborn` e `matplotlib` para plotar o gráfico da distribuição, permitindo ver visualmente onde a maioria dos dados se concentra.



\### 3. Cálculos de Probabilidade (O foco)

Utiliza a biblioteca `scipy.stats` (função `norm.cdf`) para calcular as chances exatas para cenários reais:

\- \*\*P(X < k):\*\* Probabilidade de um valor ser \*menor\* que um número específico.

\- \*\*P(X > k):\*\* Probabilidade de um valor ser \*maior\* que um número específico.

\- \*\*P(a < X < b):\*\* Probabilidade de um valor cair \*entre\* dois números (Intervalo).



\### 4. Para que serve na vida real?

\- Responder coisas como: "Qual a probabilidade de um cliente gastar mais de R$ 500,00?" ou "Qual o risco da produção cair abaixo de 1000 peças?".

