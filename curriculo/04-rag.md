# 4. RAG e Knowledge Engineering

[← Módulo anterior](03-llm-engineering.md) · [Índice](../README.md) · [Próximo módulo →](05-agentic-engineering.md)

**Semanas 21–25 · 25 horas**

Recuperar contexto relevante, citar evidências e reconhecer ausência de informação.

## Mapa conceitual

```mermaid
flowchart LR
 A[Documentos] --> B[Chunking]
 B --> C[Embeddings e índice]
 Q[Pergunta] --> D[Busca híbrida]
 C --> D
 D --> E[Filtros e reranking]
 E --> F[Contexto autorizado]
 Q --> G[LLM]
 F --> G
 G --> H[Resposta com evidência ou abstinência]
```

## Materiais de referência

- [Google — Embeddings (PT-BR)](https://developers.google.com/machine-learning/crash-course/embeddings?hl=pt-BR)
- [pgvector — documentação](https://github.com/pgvector/pgvector)
- [Ragas — métricas](https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/)
- [Hugging Face — Sentence Transformers](https://www.sbert.net/)

Leia apenas os tópicos indicados para cada semana, não os cursos completos. Materiais majoritariamente gratuitos; execução de APIs pode ter custo. Use simuladores ou alternativas locais quando necessário.

## Plano semanal

### Semana 21 — Embeddings e similaridade

- **Sessão A (90 min) — teoria:** Google Embeddings: representações, distância cosseno e recuperação.
- **Sessão B (90 min) — exercício:** Indexe 20 pequenos documentos e consulte vetores com perguntas rotuladas.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Calcule Recall@5 em 10 consultas; explique por que proximidade não garante verdade.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 22 — Chunking e metadados

- **Sessão A (90 min) — teoria:** Revisão de embeddings; tamanho, overlap, seções, metadados e versionamento.
- **Sessão B (90 min) — exercício:** Compare três estratégias de chunking com conjunto fixo de perguntas e documentos.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Reporte Recall@5 e tamanho de contexto, escolha com base nos resultados.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 23 — PostgreSQL e pgvector

- **Sessão A (90 min) — teoria:** pgvector: tipos, operadores, índices exatos e aproximados.
- **Sessão B (90 min) — exercício:** Persista vetores e metadados; compare consulta exata e índice aproximado quando houver volume suficiente.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** SQL reproduzível, medidas de latência e qualidade; justificar caso volume não sustente comparação.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 24 — Busca híbrida e reranking

- **Sessão A (90 min) — teoria:** pgvector e busca textual do PostgreSQL; RRF, filtros e reranking.
- **Sessão B (90 min) — exercício:** Compare BM25/busca textual, busca vetorial e combinação; reranque pequeno conjunto de candidatos.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Reporte Recall@5 e latência nas mesmas consultas; filtros respeitam acesso.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 25 — Projeto: RAG completo

- **Sessão A (90 min) — teoria:** Ragas: métricas; groundedness, citações, abstinência e ataques por documentos.
- **Sessão B (90 min) — exercício:** Crie Q&A com citações identificáveis, recuperação filtrada e resposta sem evidência tratada.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Pelo menos 80% em 20 questões reservadas, incluindo casos sem resposta; nenhuma citação inventada nos casos avaliados.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

## Projeto obrigatório: Knowledge Engine

Construa incrementalmente os exercícios do módulo. Ao final, publique um README técnico com propósito, passos para reproduzir, alternativas, métricas, limitações, testes e próximos passos.

**Aplicação opcional em projeto real:** Indexar ADRs, especificações e documentação sanitizada; nunca usar material privado em um repositório público sem autorização.

**Gate do módulo:** todas as semanas aprovadas; projeto demonstrável; nota ≥ 8/10 e prática ≥ 7/10; nenhuma falha crítica conhecida sem tratamento. Se necessário, faça recuperação antes de avançar.

[← Módulo anterior](03-llm-engineering.md) · [Índice](../README.md) · [Próximo módulo →](05-agentic-engineering.md)

