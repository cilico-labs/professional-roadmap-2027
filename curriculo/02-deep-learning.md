# 2. Deep Learning, NLP e Transformers

[← Módulo anterior](01-fundamentos-ml.md) · [Índice](../README.md) · [Próximo módulo →](03-llm-engineering.md)

**Semanas 8–14 · 35 horas**

Compreender treinamento, tokenização, attention, geração e inferência a partir dos componentes fundamentais.

## Mapa conceitual

```mermaid
flowchart LR
 A[Texto] --> B[Tokens]
 B --> C[Embeddings]
 C --> D[Blocos Transformer]
 D --> E[Logits]
 E --> F[Amostragem]
 F --> G[Próximo token]
 G -->|Novo contexto| B
```

## Materiais de referência

- [PyTorch — Learn the Basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html)
- [Google — Redes neurais (PT)](https://developers.google.com/machine-learning/crash-course/neural-networks?hl=pt)
- [Hugging Face — LLM Course](https://huggingface.co/learn/llm-course/en/chapter1/1)
- [Stanford CS336](https://cs336.stanford.edu/spring2025/)
- [fast.ai — curso](https://course.fast.ai/)

Leia apenas os tópicos indicados para cada semana, não os cursos completos. Materiais majoritariamente gratuitos; execução de APIs pode ter custo. Use simuladores ou alternativas locais quando necessário.

## Plano semanal

### Semana 08 — Neurônios e ativações

- **Sessão A (90 min) — teoria:** Google: redes neurais; perceptron, bias, sigmoid e ReLU.
- **Sessão B (90 min) — exercício:** Implemente um neurônio em NumPy e compare ativações para entradas diferentes.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Explique pesos, bias, não linearidade e calcule a saída de um neurônio sem biblioteca.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 09 — PyTorch e backpropagation

- **Sessão A (90 min) — teoria:** PyTorch: tensors, build model, autograd e optimization.
- **Sessão B (90 min) — exercício:** Treine uma MLP pequena; inspecione gradientes e compare saída antes/depois de atualizar pesos.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Forward e backward funcionam; explique a regra da cadeia e a função de optimizer.zero_grad.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 10 — Treinamento e hiperparâmetros

- **Sessão A (90 min) — teoria:** PyTorch: datasets, dataloaders, optimization e save/load.
- **Sessão B (90 min) — exercício:** Treine classificador pequeno com duas taxas de aprendizado e compare curvas de treino/validação.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Modelo recarregável; valide em dados distintos e explique trade-offs.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 11 — Tokenização

- **Sessão A (90 min) — teoria:** Hugging Face: tokenizers; BPE, vocabulário, IDs e tokens especiais.
- **Sessão B (90 min) — exercício:** Treine ou execute um tokenizer pequeno; compare português, inglês e código e observe tokens desconhecidos.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Explique BPE e por que palavras e tokens não são equivalentes; tabela com 10 amostras.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 12 — Embeddings e attention

- **Sessão A (90 min) — teoria:** Hugging Face: Transformers; Stanford: atenção e fundamentos; Q, K, V e softmax.
- **Sessão B (90 min) — exercício:** Implemente scaled dot-product attention com NumPy ou PyTorch, incluindo máscara causal.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Teste dimensões e soma das probabilidades; demonstre que futuros tokens estão mascarados.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 13 — Transformer e decoder autoregressivo

- **Sessão A (90 min) — teoria:** Stanford: arquitetura; residual, layer norm, positional encoding, multi-head attention.
- **Sessão B (90 min) — exercício:** Monte ou execute um Transformer pequeno e inspecione logits e previsão do próximo token.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Explique o fluxo token → embedding → blocos → logits; diferencie treinamento e inferência.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 14 — Inferência e geração

- **Sessão A (90 min) — teoria:** Hugging Face: geração e modelos; temperatura, top-k, top-p, contexto, quantização e KV cache.
- **Sessão B (90 min) — exercício:** Crie playground com prompts fixos, compare amostragem e, se viável, precisão/quantização local.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Relatório com parâmetros, latência e memória observada ou estimada com método; explique trade-offs.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

## Projeto obrigatório: LLM Playground

Construa incrementalmente os exercícios do módulo. Ao final, publique um README técnico com propósito, passos para reproduzir, alternativas, métricas, limitações, testes e próximos passos.

**Aplicação opcional em projeto real:** Entender consumo de contexto, diferenças de tokenização e limites de inferência para decisões de modelos.

**Gate do módulo:** todas as semanas aprovadas; projeto demonstrável; nota ≥ 8/10 e prática ≥ 7/10; nenhuma falha crítica conhecida sem tratamento. Se necessário, faça recuperação antes de avançar.

[← Módulo anterior](01-fundamentos-ml.md) · [Índice](../README.md) · [Próximo módulo →](03-llm-engineering.md)

