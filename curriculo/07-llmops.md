# 7. LLMOps, infraestrutura e modelos locais

[← Módulo anterior](06-ai-evals.md) · [Índice](../README.md) · [Próximo módulo →](08-seguranca-capstone.md)

**Semanas 39–44 · 30 horas**

Operar capacidade, orçamento, confiabilidade e eficiência da inferência.

## Mapa conceitual

```mermaid
flowchart TD
 A[Fila] --> B[Política e orçamento]
 B --> C{Admitido?}
 C -->|Não| D[Aguardar ou bloquear]
 C -->|Sim| E[Router]
 E --> F[Executor elegível]
 F --> G[Telemetria e ledger]
 G --> H{Falha recuperável?}
 H -->|Sim e limite disponível| E
 H -->|Não| I[Estado terminal]
```

## Materiais de referência

- [LiteLLM — Router](https://docs.litellm.ai/docs/router/learn/concepts)
- [LiteLLM — Reliability](https://docs.litellm.ai/docs/router/learn/reliability)
- [Langfuse — Observability](https://langfuse.com/docs/observability/overview)
- [OpenTelemetry (PT)](https://opentelemetry.io/pt/docs/concepts/signals/)
- [Ollama — API](https://github.com/ollama/ollama/blob/main/docs/api/introduction.mdx)
- [vLLM — Quickstart](https://docs.vllm.ai/en/latest/getting_started/quickstart/)
- [Hugging Face — PEFT](https://huggingface.co/docs/peft/main/en/quicktour)

Leia apenas os tópicos indicados para cada semana, não os cursos completos. Materiais majoritariamente gratuitos; execução de APIs pode ter custo. Use simuladores ou alternativas locais quando necessário.

## Plano semanal

### Semana 39 — Observabilidade

- **Sessão A (90 min) — teoria:** OpenTelemetry: traces, métricas e logs; Langfuse: tracing.
- **Sessão B (90 min) — exercício:** Instrumente um fluxo com trace de chamadas, tool execution e erros; redija prompts sensíveis.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Trace correlacionado por execução, com duração, status e uso observado quando fornecido.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 40 — Consumo, orçamento e cache

- **Sessão A (90 min) — teoria:** LiteLLM; token accounting, limites, reservas, caching e estimativas.
- **Sessão B (90 min) — exercício:** Implemente ledger e admission control simulado com reservas e reconciliação pós-run.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Teste concorrência, orçamento esgotado e dados incompletos; distinguir tokens medidos de estimativas e cotas de assinatura.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 41 — Model routing e fallback

- **Sessão A (90 min) — teoria:** LiteLLM Router/Reliability: capacidade, elegibilidade, retry e cooldown.
- **Sessão B (90 min) — exercício:** Roteie tarefas por risco, habilidade, custo e disponibilidade; simule rate limit e falha.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Fallback limitado e auditável; circuit breaker impede looping; revisão independente respeita elegibilidade.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 42 — Modelos locais e quantização

- **Sessão A (90 min) — teoria:** Ollama API; formatos, memória, KV cache e throughput.
- **Sessão B (90 min) — exercício:** Execute modelo pequeno compatível localmente e compare parâmetros ou quantizações disponíveis.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Meça RAM/VRAM quando acessível, tokens/s, latência e qualidade; registre hardware e configurações.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 43 — Serving e concorrência

- **Sessão A (90 min) — teoria:** vLLM Quickstart: batching, serving e concorrência; backpressure.
- **Sessão B (90 min) — exercício:** Execute benchmark local com carga pequena; vLLM apenas se ambiente suportado, senão simulador documentado.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Registre p50/p95, vazão e saturação; explique efeitos de batching e filas.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 44 — Fine-tuning, LoRA e projeto Ops

- **Sessão A (90 min) — teoria:** Hugging Face PEFT: LoRA, dados, fine-tuning versus RAG; consolidação do dashboard de métricas.
- **Sessão B (90 min) — exercício:** Execute ajuste pequeno ou notebook limitado; compare baseline e modelo adaptado. Consolide router+ledger+telemetria.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Teste reservado e resultados honestos, incluindo ajuste sem ganho; nenhum gasto novo sem autorização.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

## Projeto obrigatório: AI Operations Platform

Construa incrementalmente os exercícios do módulo. Ao final, publique um README técnico com propósito, passos para reproduzir, alternativas, métricas, limitações, testes e próximos passos.

**Aplicação opcional em projeto real:** Prototipar roteamento, controle de capacidade e telemetria com simuladores antes de integração real.

**Gate do módulo:** todas as semanas aprovadas; projeto demonstrável; nota ≥ 8/10 e prática ≥ 7/10; nenhuma falha crítica conhecida sem tratamento. Se necessário, faça recuperação antes de avançar.

[← Módulo anterior](06-ai-evals.md) · [Índice](../README.md) · [Próximo módulo →](08-seguranca-capstone.md)

