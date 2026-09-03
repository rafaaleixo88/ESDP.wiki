# Alfa Implantação (Implementation)

O **Alfa Implantação** é o principal elemento especializado da extensão ESDP. Ele representa a evolução da implantação de software ao longo de todo o seu ciclo de vida, desde o alinhamento inicial do projeto até a consolidação da solução em operação.

## Definição

> **Implantação (Implementation)** — representa a evolução da implantação de software desde seu início até sua estabilização em ambiente produtivo, permitindo acompanhar o progresso da iniciativa por meio de estados bem definidos.

| Propriedade | Valor |
| --- | --- |
| **Área de Interesse** | Solução (Solution) |
| **Número de estados** | 9 |
| **Estado inicial** | Iniciada |
| **Estado final** | Estabilizada |
| **Cartões de verificação** | Um por estado |

## Por que um novo Alfa era necessário

O Kernel Essence trata a implantação como um único Espaço de Atividade dentro da área Solução — "Implantar o Sistema". Para projetos de **desenvolvimento**, essa granularidade é suficiente: a implantação é uma etapa entre outras.

Para projetos cujo objeto **é** a implantação, ela não é. Um projeto de implantação de ERP, por exemplo, envolve meses de trabalho distribuídos entre kick-off, escopo, requisitos, parametrização, integrações, migração de dados, testes, homologação, treinamento, Go-Live e estabilização. Representar tudo isso como um espaço de atividade único elimina justamente a informação que o gestor precisa acompanhar.

Nenhum dos sete Alfas originais preenche essa lacuna:

- **Sistema de Software** representa a solução em si, não o processo de colocá-la em uso na organização;
- **Requisitos** representa o que a solução deve fazer, não o avanço de sua disponibilização;
- **Trabalho** representa o esforço realizado, não a condição alcançada pela implantação.

## Os nove estados

```
Iniciada → Planejada → Definida → Configurada → Testada
        → Homologada → Em Produção → Operacional → Estabilizada
```

Cada estado representa uma **condição observável** alcançada pela implantação. A transição entre estados ocorre quando os critérios do respectivo cartão de verificação são satisfeitos.

![Cartão do Alfa Implantação com seus nove estados](assets/Est_Alfas_Imp.png)

*Cartão do Alfa Implantação (Implementation). Fonte: Elaborado pelo autor.*

Detalhamento completo: [[Estados do Alfa Implantação|ESDP-Estados-do-Alfa-Implantação]]
Listas de verificação: [[Cartões de Verificação|ESDP-Cartões-de-Verificação]]

## Como usar na prática

1. A equipe avalia, em conjunto, qual o estado atual da implantação, usando os cartões de verificação.
2. Divergências de percepção entre os participantes são discutidas — elas costumam revelar entendimentos diferentes sobre o mesmo projeto.
3. Identificado o estado atual, o cartão do estado seguinte indica quais condições ainda precisam ser satisfeitas.
4. Os [[Espaços de Atividade|ESDP-Espaços-de-Atividade]] indicam qual trabalho conduz a essa transição.

---

🔼 [[Voltar para Alfas do ESDP|ESDP-Alfas]] ➡️ [[Próximo: Estados do Alfa Implantação|ESDP-Estados-do-Alfa-Implantação]]
