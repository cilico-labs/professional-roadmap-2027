# 3. LLM Engineering

[← Módulo anterior](02-deep-learning.md) · [Índice](../README.md) · [Próximo módulo →](04-rag.md)

**Semanas 15–20 · 30 horas**

Construir aplicações robustas, tipadas e independentes de provedores.

## Mapa conceitual

```mermaid
flowchart TD
 A[Aplicação] --> B[Contrato tipado]
 B --> C[Gateway]
 C --> D[Adaptador API A]
 C --> E[Adaptador API B]
 C --> F[Modelo local]
 C --> G[Adaptador CLI autorizado]
 C --> H[Validação e métricas]
```

## Materiais de referência

- [OpenAI — Prompting](https://developers.openai.com/api/docs/guides/prompting)
- [OpenAI — Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs)
- [OpenAI — Function Calling](https://developers.openai.com/api/docs/guides/function-calling)
- [Anthropic — Tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [OpenAI — Streaming](https://developers.openai.com/api/docs/guides/streaming-responses)
- [FastAPI — Tutorial](https://fastapi.tiangolo.com/pt/tutorial/)

Leia apenas os tópicos indicados para cada semana, não os cursos completos. Materiais majoritariamente gratuitos; execução de APIs pode ter custo. Use simuladores ou alternativas locais quando necessário.

## Plano semanal

### Semana 15 — APIs, SDKs e contratos

- **Sessão A (90 min) — teoria:** Documentação OpenAI/Anthropic; autenticação, mensagens, parâmetros e respostas.
- **Sessão B (90 min) — exercício:** Integre dois adaptadores (real quando autorizado, mock/local quando necessário) com contrato tipado e timeouts.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Mesmo teste de contrato nos dois; diferencie credenciais de API e assinaturas CLI.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 16 — Prompt e context engineering

- **Sessão A (90 min) — teoria:** OpenAI Prompting: instruções, exemplos, versões e contexto.
- **Sessão B (90 min) — exercício:** Compare três prompts sobre 10 entradas fixas, registre versão, custo disponível e erros.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Critério de acerto definido antecipadamente; escolha justificada com evidências.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 17 — Structured outputs

- **Sessão A (90 min) — teoria:** OpenAI Structured Outputs: JSON Schema, Pydantic, validação e recusas.
- **Sessão B (90 min) — exercício:** Produza uma especificação de tarefa estruturada; valide formatos, campos ausentes, erro e recusa.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** 100% das respostas são válidas ou tratadas explicitamente, sem parse silencioso de dados inválidos.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 18 — Tool calling

- **Sessão A (90 min) — teoria:** OpenAI Function Calling e Anthropic Tool use; schema, autorização e execução.
- **Sessão B (90 min) — exercício:** Implemente duas ferramentas de leitura em sandbox, allowlist, validação e testes de erro.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Teste impede argumento inválido, ferramenta não autorizada e ação fora de escopo.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 19 — Streaming, sessão e contexto

- **Sessão A (90 min) — teoria:** OpenAI Streaming e FastAPI; SSE, cancelamento, janela de contexto, resumo e histórico.
- **Sessão B (90 min) — exercício:** Exponha SSE, simule desconexão, truncamento e erro de provedor; imponha limites.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Cancelamento encerra recursos; histórico isolado por sessão; falhas visíveis ao usuário.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 20 — Projeto: Gateway

- **Sessão A (90 min) — teoria:** Revisão dos contratos, adapters, cache e tratamento de erros.
- **Sessão B (90 min) — exercício:** Consolide modelos, ferramentas, sessões, streaming e métricas em gateway; implemente mocks reprodutíveis.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Troque adaptador sem alterar negócio; testes de contrato e README em inglês.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

## Projeto obrigatório: AI Gateway

Construa incrementalmente os exercícios do módulo. Ao final, publique um README técnico com propósito, passos para reproduzir, alternativas, métricas, limitações, testes e próximos passos.

**Aplicação opcional em projeto real:** Propor contratos comuns para executores e APIs, conservando diferenças entre modos de execução.

**Gate do módulo:** todas as semanas aprovadas; projeto demonstrável; nota ≥ 8/10 e prática ≥ 7/10; nenhuma falha crítica conhecida sem tratamento. Se necessário, faça recuperação antes de avançar.

[← Módulo anterior](02-deep-learning.md) · [Índice](../README.md) · [Próximo módulo →](04-rag.md)

