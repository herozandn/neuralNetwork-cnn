# E0: sprints, metas e definição de pronto

Sprints de 1 semana, 10 h por semana (2 h por dia, 5 dias). Horas = estimativas a recalibrar. O quadro está em `quadro-scrum-E0.csv`.

## Sprints e metas
| Sprint | Período | Meta (o que estará verdadeiro no fim) | Horas planejadas |
|---|---|---|---|
| S1 | 10–16/12 | Entendo a convolução e como ela vira multiplicação de matrizes; notas de CNN prontas | 9,5 |
| S2 | 17–23/12 | Entendo onde CPU, GPU e TPU diferem; previsões H1–H4 escritas antes de medir | 10 |
| S3 | 24–30/12 | Repositório de pé; ReLU e max pooling prontos, com gradiente verificado | 7,5 (feriados) |
| S4 | 31/12–06/01 | Passada para frente da rede completa, com todas as camadas verificadas | 10 (feriados) |
| S5 | 07–13/01 | Rede treinando: backward completo e teste de sobreajuste passando | 9,5 |
| S6 | 14–20/01 | Rede treinada no CIFAR-10 com acurácia acima do limiar e pesos salvos | 11 |
| S7 | 21–27/01 | E0 fechada (4 critérios) e E1 preparada | 8 (0,5 h opcional) |
| **Total** | | | **65,5 de 70 h** (~4,5 h de folga) |

## Definição de pronto (DoD)

**De cada item de implementação:** código com teste passando, commit no Git com mensagem clara, diário atualizado com a próxima ação.
**De cada item de leitura/nota:** nota escrita nas suas palavras, fontes ligadas, previsão atualizada se couber.
**Da E0 inteira (os 4 critérios):**
- [ ] Gradiente numérico passando em cada camada
- [ ] Teste de sobreajuste passando
- [ ] Acurácia no CIFAR-10 acima do limiar fixado após a 1ª rodada completa (bem acima do acaso, 10%)
- [ ] Pesos treinados salvos e recarregáveis

## Cerimônias (enxutas, 0,5 h por sprint, já contadas)
- **Planning (início):** escolher da lista as tarefas da sprint e conferir a meta.
- **Review (fim):** a meta foi atingida? O que está pronto segundo o DoD?
- **Retro (fim):** modelo abaixo.

## Regras
1. **No máximo 2 itens em andamento** ao mesmo tempo.
2. **Nada entra na sprint fora do backlog.** Ideia nova vai para o backlog, não para a sprint atual.
3. Item que não ficar pronto volta ao backlog, e a **retro** diz por quê.
4. Preencha "Horas reais" em cada item. Ao fim da S2, recalibre as estimativas das sprints seguintes.
5. As colunas são: **Backlog > A fazer > Em andamento > Em verificação > Concluído**. "Em verificação" é onde o teste ou a conferência do critério acontece.

## Modelo de retrospectiva
```
### Retro S_ (AAAA-MM-DD)
Meta atingida? sim / parcial / não
Horas planejadas: __ | reais: __
O que funcionou:
O que travou:
O que muda na próxima sprint:
```
