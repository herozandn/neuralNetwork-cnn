# LOG de alterações não previstas

Registre aqui toda alteração fora do plano (escopo, decisão, dependência, arquivo). Se uma funcionalidade sair muito do escopo, o Sênior recomenda descartar, e a decisão fica anotada aqui.

## Modelo
```
### AAAA-MM-DD
**O que mudou:**
**Por quê:**
**Impacto (escopo / horas):**
**Decisão:** manter / descartar
```

---

### (preencher a data)
**O que mudou:** o conjunto de treino da E0 passa do MNIST para o CIFAR-10 (3×32×32, 10 classes).
**Por quê:** quero treinar a rede com imagens mais complexas e coloridas.
**Impacto (escopo / horas):** S6 +1,5 h (carga +0,5 h; treino completo +1 h), compensadas pelo item opcional de JAX da S7 (2 h para 0,5 h); o total planejado segue em 64 h. O limiar de acurácia deixa de ser fixo (era ≥ 95% no MNIST) e passa a ser fixado após a primeira rodada completa no CIFAR-10. O formato 3×32×32 entra também na grade do benchmark.
**Decisão:** manter

### (preencher a data)
**O que mudou:** a convolução passa a ter **padding 1** (antes: sem padding), e a arquitetura da CNN foi definida (16 e 32 filtros, densa de 128).
**Por quê:** manter o tamanho espacial, dar mais peso às bordas e seguir a arquitetura padrão.
**Impacto (escopo / horas):** S4 +1,5 h (item da convolução passa de 1 h para 2,5 h); total planejado 65,5 h e folga de ~4,5 h. O custo de cálculo sobe cerca de 43% e o número de parâmetros cerca de 75% em relação à versão sem padding, o que alonga o treino da S6.
**Decisão:** manter
