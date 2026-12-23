# Guia de estudo

[← Índice](README.md)

## Ritmo

O calendário é relativo: inicie quando puder. Com 5 horas/semana, são 48 semanas efetivas, mais recuperação ou pausas. Sugestão: terça 90 min, quinta 90 min e sábado 120 min. Ajuste dias sem aumentar a carga.

| Sessão | Atividade | Tempo |
|---|---|---:|
| A | 15 min revisão, 60 min fonte original, 15 min perguntas | 90 min |
| B | 15 min hipótese, 60 min implementação, 15 min testes | 90 min |
| C | 70 min projeto, 30 min avaliação, 20 min explicação/documentação | 120 min |

```mermaid
flowchart LR
 A[Aprender] --> B[Experimentar]
 B --> C[Aplicar]
 C --> D[Avaliar]
 D --> E[Explicar]
 E --> F{Aprovado?}
 F -->|Sim| G[Próxima semana]
 F -->|Não| H[Recuperar lacunas]
 H --> A
```

## Pré-requisitos e ambiente

Experiência com programação, Git, HTTP, testes e terminal. Estude Python mesmo se já dominar TypeScript, Java ou Flutter. Use uma versão estável compatível com as dependências, venv ou uv, Git, pytest, Jupyter, NumPy, PyTorch (CPU inicialmente), Docker e PostgreSQL quando necessários. FastAPI/Pydantic para serviços; Node/TypeScript opcionais para integrações ou interfaces.

```sh
mkdir ai-engineering-lab
cd ai-engineering-lab
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pytest numpy
git init
```

Windows PowerShell: use `.venv\Scripts\Activate.ps1` (observe políticas locais). Instale as dependências específicas apenas quando o módulo exigir e versione o arquivo de dependências. Mantenha `.venv`, `.env`, credenciais e datasets privados fora do Git. Use chaves fictícias em exemplos.

Estrutura sugerida do **seu** laboratório (este repositório é o currículo, não contém soluções):

```text
ai-engineering-lab/
  labs/week-01/
    README.md
    src/
    tests/
    notes.md
  projects/
  benchmarks/
  assessments/
  capstone/
```

## Uso de IA durante a formação

1. Tente resolver primeiro, escreva hipótese e testes.
2. Peça ao mentor explicação, perguntas socráticas ou pistas, não a solução integral.
3. Revise código sugerido por ferramentas, execute e explique cada decisão.
4. Registre intervenções da IA. Para avaliação, responda perguntas conceituais sem assistência.
5. Em dupla, faça revisão cruzada assíncrona e alterne o papel de avaliador.

## Idioma e custo

Leia as fontes originais em inglês quando possível, discuta em português e escreva resumos, README e apresentação em inglês. Utilize recursos gratuitos, simulações, modelos pequenos locais e credenciais autorizadas. Assinatura de chat/CLI não é necessariamente crédito de API; não utilize tokens/segredos de outros serviços nem automatize usos fora dos termos. Não contrate hardware, serviços ou GPUs para concluir o plano. Se o hardware não suportar uma atividade, use notebook pequeno/CPU ou simule e documente a limitação.

## Segurança desde a primeira semana

Dados sintéticos, menor privilégio, permissões explícitas, validação de entradas, exclusão de secrets dos logs e Git. Ferramentas com efeitos irreversíveis apenas em sandbox e com política de autorização; nunca teste contra recursos de terceiros sem permissão.
