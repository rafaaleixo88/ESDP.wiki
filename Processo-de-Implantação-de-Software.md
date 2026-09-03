# Processo de Implantação de Software

A partir dos elementos identificados na [[Revisão Sistemática da Literatura|Revisão-Sistemática-da-Literatura]] e no [[Survey]], foi elaborado um processo de implantação de software destinado a representar as principais fases observadas em projetos reais.

O objetivo desse processo **não é substituir metodologias ou modelos de gerenciamento existentes**, mas fornecer uma visão conceitual capaz de representar a evolução da implantação desde o alinhamento inicial do projeto até sua estabilização em ambiente produtivo.

O processo foi concebido de maneira independente de tecnologias específicas, modelos de desenvolvimento ou abordagens de gerenciamento de projetos.

![As nove fases do processo de implantação de software](assets/ProcImpSoftware.png)

*Processo de Implantação de Software. Fonte: Elaborado pelo autor com base nos resultados da RSL e do Survey.*

## As nove fases

```
Kick-off → Escopo → Requisitos → Configuração e Adequação → Testes
        → Homologação → Produção → Go-Live → Estabilização
```

| # | Fase | Objetivo central |
| --- | --- | --- |
| 1 | [Kick-off](Fase-Kick-off) | Formalizar o início e alinhar as partes interessadas |
| 2 | [Escopo](Fase-Escopo) | Definir os limites da implantação |
| 3 | [Requisitos](Fase-Requisitos) | Compreender e documentar as necessidades |
| 4 | [Configuração e Adequação](Fase-Configuração-e-Adequação) | Preparar a solução para o contexto organizacional |
| 5 | [Testes](Fase-Testes) | Verificar tecnicamente a solução configurada |
| 6 | [Homologação](Fase-Homologação) | Validar a solução sob a perspectiva do usuário |
| 7 | [Produção](Fase-Produção) | Disponibilizar tecnicamente no ambiente produtivo |
| 8 | [Go-Live](Fase-Go-Live) | Iniciar a operação real pelos usuários |
| 9 | [Estabilização](Fase-Estabilização) | Consolidar a operação e concluir a implantação |

## Duas distinções que costumam ser confundidas

**Testes ≠ Homologação.** Os Testes verificam aspectos técnicos e funcionais da solução; a Homologação confirma que o sistema atende às necessidades do negócio, sob a perspectiva de quem vai usá-lo. São validações diferentes, com responsáveis diferentes.

**Produção ≠ Go-Live.** A fase de Produção trata da **disponibilização técnica** da solução no ambiente produtivo; o Go-Live caracteriza o **início efetivo da operação** pelos usuários. Um sistema pode estar tecnicamente em produção sem que ninguém o esteja utilizando — e essa distinção é justamente o que separa dois estados distintos do [[Alfa Implantação|Alfa-Implantação]].

## Do processo à extensão

Cada uma dessas nove fases foi mapeada para um estado do Alfa Implantação e para um Espaço de Atividade correspondente. Esse mapeamento é o que transforma um processo descritivo em um instrumento de acompanhamento — veja a [[Rastreabilidade|ESDP-Rastreabilidade]].

---

🔼 [[Voltar para ESDP|ESDP]] ➡️ [[Próximo: Fase Kick-off|Fase-Kick-off]]
