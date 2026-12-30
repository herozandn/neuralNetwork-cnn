# Escopo da E0 (CNN em NumPy, pré-IC)

Período: 10/12 a 27/01 · 70 h disponíveis (10 h por semana) · 64 h planejadas.

## Dentro
- Camadas: convolução (im2col, stride 1, padding 1), ReLU, max pooling, densa, softmax + entropia cruzada, cada uma com `forward` e `backward`.
- Rede completa: passada para frente, backward e laço de treino (SGD com minibatch).
- Verificação: gradiente numérico por camada e na rede; sobreajuste de 10 a 20 exemplos; teste de formatos.
- CIFAR-10: carga, treino em subconjunto e completo, medição da acurácia no conjunto de teste.
- Pesos salvos e recarregáveis (`.npz`).
- Documentação: diário, notas de conceito, LEIA-ME do `cnn-numpy`.
- Leituras e notas das sprints S1 e S2; fichas da E0 e da E1.

## Fora
- Qualquer framework de deep learning; JAX, GPU e TPU (são da E1 em diante).
- Fruits-360 e outros datasets além do CIFAR-10.
- Stride variável, outros valores de padding, batch norm, dropout, data augmentation.
- Otimizadores além do SGD (ex.: Adam), salvo se o SGD não convergir (registrar no LOG.md).
- Otimização de velocidade além do essencial (vetorização básica sim; micro-otimizações, não).
- Interface, empacotamento, linha de comando elaborada.
- Passo de treino em acelerador e medições de desempenho (são da IC).

## Pronto da E0
- [ ] Gradiente numérico passando em cada camada
- [ ] Teste de sobreajuste passando
- [ ] Acurácia no CIFAR-10 acima do limiar fixado após a 1ª rodada completa (bem acima do acaso, 10%)
- [ ] Pesos treinados salvos e recarregáveis

## Sprints
| Sprint | Período | Meta |
|---|---|---|
| S1 | 10–16/12 | Entendo a convolução e como ela vira multiplicação de matrizes |
| S2 | 17–23/12 | Entendo CPU, GPU e TPU; previsões escritas antes de medir |
| S3 | 24–30/12 | Repositório de pé; ReLU e max pooling verificados |
| S4 | 31/12–06/01 | Passada para frente da rede completa |
| S5 | 07–13/01 | Rede treinando; sobreajuste passando |
| S6 | 14–20/01 | CIFAR-10 com acurácia acima do limiar e pesos salvos |
| S7 | 21–27/01 | E0 fechada e E1 preparada |
