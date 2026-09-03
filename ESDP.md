# ESDP

**Essence of Software Deployment Process (ESDP)** é uma extensão do Kernel Essence destinada à modelagem e ao acompanhamento de **projetos de implantação de software**.

## O problema

O processo de implantação constitui uma etapa crítica do ciclo de vida de sistemas de informação. Envolve definição de escopo, levantamento de requisitos, parametrização, integração, migração de dados, testes, homologação, treinamento e entrada em produção — e frequentemente determina se uma solução tecnicamente correta será, ou não, efetivamente utilizada pela organização.

Apesar disso, observa-se a **ausência de uma representação padronizada** que permita modelar e acompanhar esses projetos de forma independente das metodologias adotadas. Cada organização descreve sua implantação com terminologia própria, o que dificulta comparação, transferência de conhecimento e acompanhamento objetivo do progresso.

## A proposta

O ESDP especializa o Kernel Essence para o domínio de implantação, preservando integralmente sua estrutura conceitual e concentrando as especializações onde o domínio efetivamente exige.

| Elemento do Kernel | Especialização realizada no ESDP |
| --- | --- |
| **Áreas de Interesse** | Preservadas sem modificações (Cliente, Solução e Esforço) |
| **Alfas** | Mantidos os sete originais e introduzido o **Alfa Implantação (Implementation)** |
| **Estados** | Nove estados definidos para o Alfa Implantação |
| **Cartões de Verificação** | Listas de verificação criadas para avaliação objetiva de cada estado |
| **Competências** | Oito competências específicas do domínio de implantação |
| **Espaços de Atividade** | Treze espaços alinhados ao processo consolidado na pesquisa |

O elemento central da extensão é o [[Alfa Implantação|Alfa-Implantação]], responsável por representar a evolução da implantação desde seu início até sua estabilização em ambiente produtivo.

## Como o ESDP foi construído

A construção seguiu três etapas encadeadas:

1. **Evidências.** Uma [[Revisão Sistemática da Literatura|Revisão-Sistemática-da-Literatura]] (12 estudos primários, a partir de 8.029 recuperados) e um [[Survey|Survey]] com 50 profissionais atuantes em implantação.
2. **Processo.** Consolidação das evidências em um [[processo de implantação de nove fases|Processo-de-Implantação-de-Software]], independente de tecnologia e metodologia.
3. **Extensão.** Mapeamento dos elementos desse processo para os componentes do Kernel Essence, resultando nos Alfas, Estados, Competências e Espaços de Atividade do ESDP.

![Fontes de evidência para construção do ESDP](assets/FontesEvidencia_ESDP.png)

*Fontes de evidência utilizadas na construção do ESDP. Fonte: Elaborado pelo autor.*

```
Processo de Implantação  →  Kernel Essence  →  ESDP
```

![Da consolidação do processo à extensão ESDP](assets/ProcImp_Essence_ESDP.png)

*Relação entre o processo de implantação consolidado, o Kernel Essence e a extensão ESDP. Fonte: Elaborado pelo autor.*

## O que o ESDP permite

- Acompanhar o progresso de uma implantação por **estados observáveis**, e não por percentual de cronograma consumido.
- Tornar objetiva a transição entre etapas, por meio de listas de verificação.
- Representar projetos de implantação **independentemente da tecnologia** utilizada e da **metodologia de gerenciamento** adotada.
- Identificar as competências necessárias e o nível de domínio disponível na equipe.

## Nesta seção

**Processo**
- [[Processo de Implantação de Software|Processo-de-Implantação-de-Software]] — as nove fases

**Kernel ESDP**
- [[Áreas de Interesse|ESDP-Áreas-de-Interesse]]
- [[Alfas|ESDP-Alfas]]
- [[Alfa Implantação|Alfa-Implantação]]
- [[Estados do Alfa Implantação|ESDP-Estados-do-Alfa-Implantação]]
- [[Cartões de Verificação|ESDP-Cartões-de-Verificação]]
- [[Competências|ESDP-Competências]]
- [[Cartão de Competência: Implantação de Software|Cartão-de-Competência-Implantação-de-Software]]
- [[Espaços de Atividade|ESDP-Espaços-de-Atividade]]
- [[Rastreabilidade entre Espaços e Estados|ESDP-Rastreabilidade]]

---

🔼 [[Voltar para Home|Home]] ➡️ [[Próximo: Processo de Implantação de Software|Processo-de-Implantação-de-Software]]
