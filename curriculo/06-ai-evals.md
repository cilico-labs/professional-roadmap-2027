# 6. AI Evals e confiabilidade

[← Módulo anterior](05-agentic-engineering.md) · [Índice](../README.md) · [Próximo módulo →](07-llmops.md)

**Semanas 34–38 · 25 horas**

Medir qualidade e regressões de prompts, modelos, recuperação e agentes.

## Mapa conceitual

```mermaid
flowchart LR
 A[Dataset versionado] --> B[Execuções]
 B --> C[Asserções determinísticas]
 B --> D[Rubrica semântica]
 C --> E[Relatório]
 D --> E
 E --> F{Gate de regressão}
 F -->|Aprovado| G[Merge elegível]
 F -->|Falhou| H[Investigar]
```

## Materiais de referência

- [OpenAI — Evaluation Best Practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)
- [OpenAI — Agent Evals](https://developers.openai.com/api/docs/guides/agent-evals)
- [Ragas — métricas](https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/)
- [Promptfoo — documentação](https://www.promptfoo.dev/docs/)

Leia apenas os tópicos indicados para cada semana, não os cursos completos. Materiais majoritariamente gratuitos; execução de APIs pode ter custo. Use simuladores ou alternativas locais quando necessário.

## Plano semanal

### Semana 34 — Datasets e benchmarks

- **Sessão A (90 min) — teoria:** Evaluation Best Practices: objetivos, amostras, ground truth, divisão dev/teste.
- **Sessão B (90 min) — exercício:** Crie 30 cenários representativos com rótulos, critérios e casos difíceis.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Dataset versionado com teste reservado e sem dados sensíveis.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 35 — Evals determinísticos

- **Sessão A (90 min) — teoria:** Schemas, validação, assertions, chamadas de ferramentas e testes de regressão.
- **Sessão B (90 min) — exercício:** Crie testes programáticos para decisões, estrutura, autorização e resultados verificáveis.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Testes detectam pelo menos cinco falhas intencionalmente injetadas.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 36 — LLM-as-a-judge

- **Sessão A (90 min) — teoria:** Evaluation Best Practices: rubricas, julgamento semântico e limitações.
- **Sessão B (90 min) — exercício:** Compare notas de juiz com revisão humana cega em 15 exemplos; alterne ordem de pares.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Reporte concordância, divergências e vieses; critérios não críticos podem usar juiz, gates críticos determinísticos.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 37 — Agent evals

- **Sessão A (90 min) — teoria:** Agent Evals: trajetória, steps, tool selection, conclusão e custos.
- **Sessão B (90 min) — exercício:** Avalie pipeline multiagente com cenários conhecidos e registre resultados de múltiplas execuções quando possível.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Métricas de taxa de sucesso, ações erradas, iterações e consumo; incertezas documentadas.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 38 — Projeto: avaliação contínua

- **Sessão A (90 min) — teoria:** Promptfoo ou harness próprio; CI, baseline, gates e alertas.
- **Sessão B (90 min) — exercício:** Compare ao menos dois modelos/adapters em conjunto fixo e integre regressão ao CI local.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Mudança ruim bloqueada por gate explícito; relatório de qualidade, latência e custo observado/estimado.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

## Projeto obrigatório: Model Benchmark Suite

Construa incrementalmente os exercícios do módulo. Ao final, publique um README técnico com propósito, passos para reproduzir, alternativas, métricas, limitações, testes e próximos passos.

**Aplicação opcional em projeto real:** Definir qual modelo/executor é elegível por categoria de tarefa a partir de evidência própria.

**Gate do módulo:** todas as semanas aprovadas; projeto demonstrável; nota ≥ 8/10 e prática ≥ 7/10; nenhuma falha crítica conhecida sem tratamento. Se necessário, faça recuperação antes de avançar.

[← Módulo anterior](05-agentic-engineering.md) · [Índice](../README.md) · [Próximo módulo →](07-llmops.md)

