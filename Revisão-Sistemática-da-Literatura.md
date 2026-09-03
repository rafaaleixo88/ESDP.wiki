# Revisão Sistemática da Literatura

A construção de modelos conceituais e extensões de domínio requer uma compreensão fundamentada dos elementos que caracterizam o contexto investigado. Tornou-se necessário, portanto, identificar de forma sistemática quais elementos são efetivamente descritos na literatura científica como parte dos processos de implantação de software.

## Protocolo

| Item | Descrição |
| --- | --- |
| **Bases consultadas** | IEEE Xplore, Scopus, ACM Digital Library |
| **Campos de busca** | Título, resumo e palavras-chave |
| **Estudos recuperados** | 8.029 |
| **Estudos selecionados** | 12 estudos primários |
| **Diretriz de reporte** | PRISMA 2020 |

A string de busca foi definida de forma a recuperar estudos que descrevessem processos, fases, etapas ou atividades relacionadas à implantação de software, **independentemente da terminologia adotada pelos autores** — uma decisão necessária dada a heterogeneidade de vocabulário observada no domínio.

## Questões de pesquisa

**QP1** — Quais processos de implantação de software são descritos na literatura?

**QP2** — Quais são as características dos processos de implantação identificados? (fases, atores, entradas e saídas)

**QP3** — Em quais domínios os processos de implantação de software são aplicados?

## Principais resultados

### Ausência de padronização

Os estudos analisados apresentam variações significativas quanto à terminologia utilizada, ao nível de detalhamento e às metodologias empregadas. Não há uma representação comum que permita comparar ou transferir conhecimento entre contextos.

### Existência de elementos recorrentes

Apesar da ausência de padronização, foi possível identificar um conjunto de elementos que se repete entre os processos: planejamento da implantação, definição de escopo, levantamento de requisitos, configuração da solução, execução de testes, homologação pelos usuários, preparação do ambiente produtivo, entrada em operação e acompanhamento pós-implantação.

![Entradas dos processos de implantação identificados](assets/Entradas_OK.jpg)

*Entradas do Processo de Implantação identificadas na RSL. Fonte: Elaborado pelo autor.*

![Saídas dos processos de implantação identificados](assets/Saidas_OK.jpg)

*Saídas do Processo de Implantação identificadas na RSL. Fonte: Elaborado pelo autor.*

Essa recorrência é o que torna viável uma representação genérica.

### Oportunidade para representação por meio do Kernel Essence

A combinação dos dois achados anteriores — elementos recorrentes sem representação padronizada — caracteriza precisamente o tipo de lacuna que o Kernel Essence foi concebido para preencher.

## Ameaças à validade

A revisão considerou ameaças relacionadas à **validade de construção** (formulação da string de busca e possível exclusão de terminologias alternativas), **validade interna** (aplicação dos critérios de seleção e avaliação de qualidade), **validade externa** (generalização dos achados) e **confiabilidade** (reprodutibilidade do protocolo).

---

🔼 [[Voltar para Metodologia|Metodologia-da-Pesquisa]] ➡️ [[Próximo: Survey|Survey]]
