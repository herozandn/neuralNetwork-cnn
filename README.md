# neuralNetwork-cnn
Rede neural CNN criada do zero com numpy

# Organização

Projeto está nos conformes da seguinte organização:
  * Camadas: um arquivo com as classes (convolução, ReLU, pooling, densa, softmax), cada uma com forward e backward.
  * Gradiente numérico: um arquivo de utilitários, separado das camadas.
  * Testes: uma pasta com um arquivo de testes por camada.
  * Dados e treino: dois arquivos, que ficam para as sprints seguintes.
  * Raiz: os cinco arquivos de contexto (DECISOES, ESCOPO...) e um .gitignore, para não versionar os dados do CIFAR-10 nem as pastas de cache.
