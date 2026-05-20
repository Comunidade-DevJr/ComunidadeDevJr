# Projeto 4: Diagnóstico de Diabetes (Classificação Médica e Deploy)

Regressão prevê números. Classificação prevê sim ou não.
A clínica médica forneceu exames cruciais de 700 pacientes (Idade, Glicose, Pressão, Insulina, IMC). E uma coluna de ouro no fim chamada `Resultado` (1 para Positivo para Diabetes, 0 para Negativo).
Seu algoritmo salvará vidas pré-triando exames do dia seguinte no hospital.

## Requisitos Core

### 1. Lidando com Outliers Ocultos
A maioria dos datasets médicos cruzeiros (como o Pima Indians Diabetes Database) têm um erro fatal. Se você puxar o `.describe()` no Pandas, notará que a Pressão Arterial Mínima de algumas pessoas está marcada como ZERO! Ninguém vive com pressão zero. São buracos não preenchidos (`NaN`) que o digitador mascarou como 0. 
Faça uma varredura para transformar esses Zeros em NaN, e depois faça a Imputação via Média, caso contrário a IA associará "pressão zero" com ser saudável.

### 2. A Escolha do Classificador
Divida em Treino/Teste, separe X e y.
Neste projeto, em vez de usar Forest, nós avaliaremos um algoritmo linear complexo de bordas chamdo **Support Vector Machine (SVM/SVC)** ou o clássico **LogisticRegression**. Instancie e treine o modelo.

### 3. Vida real: A Matriz de Confusão e o Limiar Crítico
Se fosse uma IA de recomendar filmes, errar o filme não mata ninguém. Aqui mata.
Gere o `classification_report` e a Matriz de Confusão.
Analise: É preferível que a IA cometa Falsos Positivos (Diga que o paciente doente na verdade é saudável) ou cometa Falsos Negativos (Assuste um paciente saudável dizendo que ele está doente)?
Foque na métrica matemática correspondente à penalização de morte para que o laboratório analise os exames prioritariamente.

### 4. Deploy (Persistência)
Quando chegar no modelo final com Acurácia de +80%. 
Faça o Dump desse modelo (Salvar no HD) usando a biblioteca `joblib` num arquivo chamado `motor_medico.pkl`.

---
## Dicas
- Como bônus supremo: Junte este Projeto com o de Streamlit (Projeto 2).
Crie um arquivo `.py` web onde o médico digita manualmente os números do exame de sangue do paciente nas caixinhas (`st.number_input`), e um botão "Avaliar". 
No clique do botão, seu script de tela puxa o cérebro salvo `joblib.load()` silenciosamente e faz o `.predict()` nos números do médico, pintando o site de Verde (Negativo) ou Vermelho (Positivo para Diabetes) na hora!
