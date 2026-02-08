# MLP-From-Scratch-Numpy
Implementação didática de uma rede neural Multilayer Perceptron (MLP) construída do zero com NumPy para estudo do algoritmo Backpropagation.
# Multilayer Perceptron (MLP) do Zero em Python

Este repositório contém uma implementação didática de uma Rede Neural Artificial do tipo **Multilayer Perceptron (MLP)** utilizando apenas a biblioteca `NumPy`. O objetivo é demonstrar o funcionamento do algoritmo **Backpropagation** sem o uso de frameworks de alto nível (como TensorFlow ou PyTorch).

## 🧠 Arquitetura da Rede
- **Camada de Entrada:** 2 neurônios (ajustável).
- **Camada Intermediária:** 4 neurônios com inicialização aleatória (`np.random.uniform`).
- **Camada de Saída:** 2 neurônios (classificação binária/multi-classe).
- **Função de Ativação:** Sigmoide.



## 🚀 Como Funciona
O treinamento segue o fluxo clássico de Redes Neurais:
1. **Forward Pass:** O sinal é propagado da entrada para a saída.
2. **Cálculo do Erro:** Diferença quadrática entre a previsão e o alvo (Target).
3. **Backpropagation:** O erro é retropropagado para calcular o gradiente em relação aos pesos.
4. **Atualização de Pesos:** Utiliza-se o Gradiente Descendente com uma taxa de aprendizado (`alpha`).

## 🛠️ Tecnologias Utilizadas
- **Python 3.x**
- **NumPy:** Para operações matriciais e álgebra linear.
- **Matplotlib:** Para visualização da curva de erro durante o treinamento.

## 📈 Visualização
Ao final do treinamento, o código gera um gráfico mostrando a redução do erro ao longo dos ciclos (épocas), o que comprova a convergência e o aprendizado da rede.



## 📝 Como usar
1. Clone o repositório.
2. Certifique-se de ter as dependências instaladas: `pip install numpy matplotlib`.
3. Execute o script principal: `python mlp_sigmoide.py`.
