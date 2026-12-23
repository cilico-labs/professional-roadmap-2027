# 5. Agentic Engineering

[← Módulo anterior](04-rag.md) · [Índice](../README.md) · [Próximo módulo →](06-ai-evals.md)

**Semanas 26–33 · 40 horas**

Projetar agentes e workflows com controle explícito, estado, ferramentas e limites de execução.

## Mapa conceitual

```mermaid
flowchart TD
 A[Issue aprovada] --> B[Developer]
 B --> C[Reviewer independente]
 C --> D{Revisão aprovada?}
 D -->|Sim| E[QA]
 D -->|Não| F{Limite disponível?}
 E --> G{QA passou?}
 G -->|Sim| H[Pronto para entrega]
 G -->|Não| F
 F -->|Sim| B
 F -->|Não| I[Bloqueado com motivo]
 A -.-> J[Estado e checkpoints]
 J -.-> B
 J -.-> C
 J -.-> E
```

## Materiais de referência

- [LangChain — Overview](https://docs.langchain.com/oss/python/langchain/overview)
- [LangGraph — Overview](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangGraph — Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)
- [MCP — arquitetura](https://modelcontextprotocol.org/specification/2026-07-28/architecture/index)

Leia apenas os tópicos indicados para cada semana, não os cursos completos. Materiais majoritariamente gratuitos; execução de APIs pode ter custo. Use simuladores ou alternativas locais quando necessário.

## Plano semanal

### Semana 26 — Agente sem framework

- **Sessão A (90 min) — teoria:** Tool calling e padrão ReAct; diferença entre workflow determinístico e agente.
- **Sessão B (90 min) — exercício:** Implemente loop observe → decide → act com ferramentas simuladas e condição terminal.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Max steps, orçamento e timeout respeitados; tarefa impossível termina em bloqueio.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 27 — LangChain

- **Sessão A (90 min) — teoria:** LangChain: models, tools, agents e abstrações.
- **Sessão B (90 min) — exercício:** Reimplemente o laboratório com LangChain, mantendo testes e mesmas ferramentas.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Compare código e comportamento; explique quando não usar abstração.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 28 — LangGraph: estado e relações

- **Sessão A (90 min) — teoria:** LangGraph Overview: StateGraph, nós, edges e condicionais.
- **Sessão B (90 min) — exercício:** Construa roteamento de tickets com estado tipado e transições explícitas.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Teste caminhos de sucesso, erro e bloqueio sem depender de chamadas reais.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 29 — Persistência e retomada

- **Sessão A (90 min) — teoria:** LangGraph Persistence: checkpointer, thread e store; idempotência.
- **Sessão B (90 min) — exercício:** Simule interrupção e reexecução após checkpoint; aplique chave de idempotência.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Estado recuperado e efeito externo não duplicado nos cenários testados.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 30 — Model Context Protocol

- **Sessão A (90 min) — teoria:** MCP arquitetura: host, client, server, tools/resources/prompts.
- **Sessão B (90 min) — exercício:** Crie servidor MCP local com duas ferramentas de leitura e cliente de teste.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Demonstre descoberta, chamadas válidas/invalidas e limites de permissão.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 31 — Multiagentes e handoffs

- **Sessão A (90 min) — teoria:** LangGraph: coordenação, estados, contratos e responsabilidades.
- **Sessão B (90 min) — exercício:** Implemente Developer e Reviewer com identidades/permissões separadas e retrabalho limitado.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Termina em sucesso, rejeição ou bloqueio explícito; sem ciclos infinitos.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 32 — Human-in-the-loop e políticas

- **Sessão A (90 min) — teoria:** LangGraph: interrupts e persistência; políticas e autorização externa.
- **Sessão B (90 min) — exercício:** Adicione aprovação humana para ações críticas, com expiração e retomada.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Sem aprovação a ação não ocorre; teste negação e tentativa de bypass.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 33 — Projeto: Developer–Reviewer–QA

- **Sessão A (90 min) — teoria:** Revisão de todos os tópicos, CI e sandbox.
- **Sessão B (90 min) — exercício:** Integre pipeline a repositório de teste; modele falha de QA, revisão, retries e interrupção.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Cinco cenários reproduzíveis: sucesso, rejeição, retrabalho, indisponibilidade e bloqueio por orçamento.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

## Projeto obrigatório: Developer–Reviewer–QA

Construa incrementalmente os exercícios do módulo. Ao final, publique um README técnico com propósito, passos para reproduzir, alternativas, métricas, limitações, testes e próximos passos.

**Aplicação opcional em projeto real:** Criar provas controladas e avaliar integração ao Cilex sem substituir o runtime existente por padrão.

**Gate do módulo:** todas as semanas aprovadas; projeto demonstrável; nota ≥ 8/10 e prática ≥ 7/10; nenhuma falha crítica conhecida sem tratamento. Se necessário, faça recuperação antes de avançar.

[← Módulo anterior](04-rag.md) · [Índice](../README.md) · [Próximo módulo →](06-ai-evals.md)

