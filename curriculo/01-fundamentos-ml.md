# 1. Fundamentos matemáticos e Machine Learning

[← Início](../README.md) · [Índice](../README.md) · [Próximo módulo →](02-deep-learning.md)

**Semanas 1–7 · 35 horas**

Dominar matemática aplicada, aprendizagem supervisionada e avaliação sem depender de um LLM.

## Mapa conceitual

```mermaid
flowchart LR
 A[Dados] --> B[Treino]
 B --> C[Modelo]
 C --> D[Validação]
 D --> E{Melhor que baseline?}
 E -->|Sim| F[Teste reservado]
 E -->|Não| B
```

## Materiais de referência

- [Python (PT-BR)](https://docs.python.org/pt-br/3.14/tutorial/index.html)
- [Google ML Crash Course (PT-BR)](https://developers.google.com/machine-learning/crash-course?hl=pt-br)
- [NumPy — documentação](https://numpy.org/doc/)
- [fast.ai — Practical Deep Learning](https://course.fast.ai/)
- [scikit-learn — User Guide](https://scikit-learn.org/stable/user_guide.html)

Leia apenas os tópicos indicados para cada semana, não os cursos completos. Materiais majoritariamente gratuitos; execução de APIs pode ter custo. Use simuladores ou alternativas locais quando necessário.

## Plano semanal

### Semana 01 — Python para IA

- **Sessão A (90 min) — teoria:** Tipagem, coleções, exceções, módulos, venv, testes e JSON; tutorial Python: capítulos 4–8 e ambientes virtuais.
- **Sessão B (90 min) — exercício:** Modele tickets com campos id, título e descrição; valide entradas, classifique por regras e gere JSON. Inclua casos vazios e inválidos.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Todos os testes passam; entrada inválida não derruba o processo; explique tipagem e separação de responsabilidades.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 02 — Álgebra linear

- **Sessão A (90 min) — teoria:** NumPy: arrays e operações; vetores, matrizes, produto escalar, norma e distância.
- **Sessão B (90 min) — exercício:** Implemente produto escalar e multiplicação matricial à mão e depois em NumPy; calcule similaridade de três pares de vetores.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** 8 de 10 questões corretas e resultados iguais aos de NumPy dentro de tolerância numérica.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 03 — Estatística e probabilidade

- **Sessão A (90 min) — teoria:** Google MLCC: dados numéricos; média, mediana, variância, distribuição e probabilidade condicional.
- **Sessão B (90 min) — exercício:** Explore um dataset pequeno; calcule estatísticas, histograma e investigue valores extremos e dados ausentes.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Explique quando média/mediana divergem; relatório reproduzível com três interpretações corretas.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 04 — Cálculo e otimização

- **Sessão A (90 min) — teoria:** Google MLCC: regressão, perda e gradient descent; derivadas e regra da cadeia.
- **Sessão B (90 min) — exercício:** Implemente MSE e gradient descent em NumPy; experimente três learning rates e plote a perda.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Perda reduz com taxa adequada; explique o sinal do gradiente e quando a otimização diverge.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 05 — Regressão e classificação

- **Sessão A (90 min) — teoria:** Google MLCC: regressão linear, logística e classificação; scikit-learn: modelos lineares.
- **Sessão B (90 min) — exercício:** Treine regressão em dados sintéticos e classificação binária; compare MAE e precisão/recall com baseline simples.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Calcule métricas adequadas, explique diferença entre previsão contínua e probabilística e compare com baseline.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 06 — Generalização e validação

- **Sessão A (90 min) — teoria:** Google MLCC: datasets, generalização e overfitting; scikit-learn: model selection.
- **Sessão B (90 min) — exercício:** Separe treinamento, validação e teste; compare modelos com diferentes complexidades e faça matriz de confusão.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Sem vazamento de dados; identifique overfitting e explique escolha de métrica, incluindo F1.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 07 — Projeto: Ticket Classifier

- **Sessão A (90 min) — teoria:** Revisão de classificação textual, baseline e split; scikit-learn: text features.
- **Sessão B (90 min) — exercício:** Crie um classificador de tickets com TF-IDF e dois modelos simples; compare com o classificador por regras da semana 1.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Teste separado, relatório de métricas, casos de erro e justificativa de quando ML tradicional é preferível ao LLM.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

## Projeto obrigatório: Ticket Classifier

Construa incrementalmente os exercícios do módulo. Ao final, publique um README técnico com propósito, passos para reproduzir, alternativas, métricas, limitações, testes e próximos passos.

**Aplicação opcional em projeto real:** Triagem de issues por categoria usando dados sintéticos antes de analisar integração à plataforma de engenharia.

**Gate do módulo:** todas as semanas aprovadas; projeto demonstrável; nota ≥ 8/10 e prática ≥ 7/10; nenhuma falha crítica conhecida sem tratamento. Se necessário, faça recuperação antes de avançar.

[← Início](../README.md) · [Índice](../README.md) · [Próximo módulo →](02-deep-learning.md)

