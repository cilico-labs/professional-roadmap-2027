# Projetos e capstone

[← Índice](README.md)

Cada módulo entrega um projeto independente; integre somente componentes úteis. Não copie sistemas reais ou dados privados. Use cenários de tickets fictícios, documentos autorizados e repositórios sandbox.

- **[Ticket Classifier](curriculo/01-fundamentos-ml.md):** Dominar matemática aplicada, aprendizagem supervisionada e avaliação sem depender de um LLM. Aplicação opcional: Triagem de issues por categoria usando dados sintéticos antes de analisar integração à plataforma de engenharia.
- **[LLM Playground](curriculo/02-deep-learning.md):** Compreender treinamento, tokenização, attention, geração e inferência a partir dos componentes fundamentais. Aplicação opcional: Entender consumo de contexto, diferenças de tokenização e limites de inferência para decisões de modelos.
- **[AI Gateway](curriculo/03-llm-engineering.md):** Construir aplicações robustas, tipadas e independentes de provedores. Aplicação opcional: Propor contratos comuns para executores e APIs, conservando diferenças entre modos de execução.
- **[Knowledge Engine](curriculo/04-rag.md):** Recuperar contexto relevante, citar evidências e reconhecer ausência de informação. Aplicação opcional: Indexar ADRs, especificações e documentação sanitizada; nunca usar material privado em um repositório público sem autorização.
- **[Developer–Reviewer–QA](curriculo/05-agentic-engineering.md):** Projetar agentes e workflows com controle explícito, estado, ferramentas e limites de execução. Aplicação opcional: Criar provas controladas e avaliar integração ao Cilex sem substituir o runtime existente por padrão.
- **[Model Benchmark Suite](curriculo/06-ai-evals.md):** Medir qualidade e regressões de prompts, modelos, recuperação e agentes. Aplicação opcional: Definir qual modelo/executor é elegível por categoria de tarefa a partir de evidência própria.
- **[AI Operations Platform](curriculo/07-llmops.md):** Operar capacidade, orçamento, confiabilidade e eficiência da inferência. Aplicação opcional: Prototipar roteamento, controle de capacidade e telemetria com simuladores antes de integração real.
- **[Plataforma de agentes orientada à produção](curriculo/08-seguranca-capstone.md):** Consolidar segurança, arquitetura, demonstração e preparação para entrevistas. Aplicação opcional: Entregar uma implementação de referência ou melhorias discretas, sem expor informações privadas nem reconstruir o produto real.

## Arquitetura de referência

![Arquitetura do capstone: oito componentes integrados](assets/capstone.svg)

```mermaid
flowchart TD
 U[Usuário ou issue] --> API[API e contratos]
 API --> O[Workflow persistente]
 O --> P[Política e orçamento]
 P --> R[Router]
 R --> E[Executores isolados]
 E --> T[Ferramentas autorizadas / MCP]
 E --> K[RAG com filtros]
 O --> V[Evals e gates]
 E --> V
 R --> L[Traces e ledger]
 V --> H[Aprovação quando exigida]
 H --> F[Entrega ou bloqueio explícito]
```

## Critérios do capstone

- README com comandos, arquitetura, versões, riscos e limites.
- Dois adaptadores intercambiáveis, com mocks se APIs indisponíveis.
- Recuperação de documentos com evidência e abstinência.
- Workflow Developer → Reviewer → QA com estado, retrabalho limitado, idempotência e retomada.
- Controle de orçamento e fallback; logs de decisão e métricas de latência/qualidade.
- Evals determinísticos, dataset reservado, relatório de resultados e CI local reproduzível.
- Testes de autorização e isolamento, segregação de identidade e proteção de secrets.
- Demo de sucesso, rejeição, recuperação após interrupção, indisponibilidade e orçamento esgotado.
- Apresentação em inglês de 10 minutos e resposta a perguntas técnicas.

## Métricas

Use sucesso por tarefa = tarefas aprovadas/total; Recall@k = relevantes recuperados/relevantes esperados (média por consulta); latência p50/p95; tokens medidos ou estimados, identificados como tais; custo conforme versão de preço observada (ou desconhecido se não medido); iterações; duplicações; taxa de bloqueio. Reporte tamanho da amostra e falhas. Compare com baseline nas mesmas condições.

Integração em projeto real é opcional após revisão técnica e autorização, preferencialmente por PR pequeno com evidências e rollback. Para a Cilico Labs, a trilha pode servir de laboratório para melhorias no Cilex sem pressupor acesso ao código ou mudança de arquitetura.
