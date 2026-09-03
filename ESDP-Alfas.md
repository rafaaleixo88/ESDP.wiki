# Alfas — ESDP

Durante a análise dos resultados desta pesquisa, observou-se que os Alfas originais do Kernel Essence **permanecem adequados** para representar grande parte dos elementos presentes em projetos de implantação. Aspectos relacionados às partes interessadas, requisitos, solução, equipe e trabalho continuam presentes nesse contexto.

Entretanto, a análise do processo de implantação consolidado evidenciou a necessidade de representar explicitamente **a evolução da própria implantação**. Embora os Alfas originais permitam acompanhar diferentes perspectivas do projeto, nenhum deles foi concebido para representar o progresso da implantação desde seu início até sua estabilização em ambiente produtivo.

Para suprir essa necessidade foi definido o [[Alfa Implantação|Alfa-Implantação]].

![Estrutura dos Alfas da extensão ESDP](assets/EstruturaAlfas_ESDP.png)

*Estrutura dos Alfas da extensão ESDP, organizados pelas Áreas de Interesse. Fonte: Elaborado pelo autor.*

## Os oito Alfas do ESDP

### Área Cliente

**Partes Interessadas (Stakeholders)** — representam as pessoas, grupos ou organizações que influenciam ou são impactados pela implantação da solução. Incluem usuários, gestores, patrocinadores e demais participantes envolvidos direta ou indiretamente.

**Oportunidade (Opportunity)** — representa as necessidades organizacionais, problemas ou oportunidades de melhoria que motivam a realização da implantação. Constitui a justificativa para execução da iniciativa.

### Área Solução

**Requisitos (Requirements)** — representam o conjunto de necessidades, funcionalidades, restrições e características que devem ser atendidas pela solução implantada, servindo como referência para configuração, validação e aceitação.

**Sistema de Software (Software System)** — representa a solução tecnológica que será implantada e utilizada pela organização. Inclui seus componentes, configurações, integrações e demais elementos necessários para suportar os processos organizacionais.

⭐ **Implantação (Implementation)** — representa a evolução da implantação de software desde seu início até sua estabilização em ambiente produtivo. **Constitui o principal elemento especializado da extensão ESDP.**

### Área Esforço

**Equipe (Team)** — representa o conjunto de profissionais responsáveis pela condução das atividades necessárias para implantação da solução, incluindo analistas, consultores, desenvolvedores, gestores e demais participantes.

**Trabalho (Work)** — representa as atividades realizadas ao longo da implantação, incluindo planejamento, levantamento de requisitos, configuração, testes, homologação, preparação do ambiente produtivo, Go-Live e estabilização.

**Forma de Trabalho (Way of Working)** — representa o conjunto de práticas, métodos, técnicas, processos e ferramentas utilizadas pela equipe para conduzir a implantação.

## Relacionamentos

A extensão ESDP estabelece relacionamentos que representam as principais interações observadas durante o processo de implantação:

```
Partes Interessadas ──identificam──▶ Oportunidade
Oportunidade ──orienta──▶ Requisitos
Requisitos ──direcionam──▶ Implantação
Sistema de Software ──é objeto de──▶ Implantação
Equipe ──executa──▶ Trabalho ──segundo──▶ Forma de Trabalho
```

As Partes Interessadas identificam e consolidam as Oportunidades que motivam a implantação. As Oportunidades orientam a definição dos Requisitos, que por sua vez direcionam a evolução da Implantação.

O Sistema de Software constitui o objeto central da implantação, sendo progressivamente configurado, validado e disponibilizado ao longo da evolução do Alfa Implantação. Paralelamente, a Equipe executa o Trabalho necessário para viabilizar a implantação, utilizando a Forma de Trabalho como mecanismo de orientação.

Diferentemente dos demais Alfas, o **Alfa Implantação constitui o elemento central do ESDP**, uma vez que sua evolução reflete diretamente o progresso da implantação e serve como principal mecanismo de acompanhamento da iniciativa.

![Alfas da extensão ESDP e seus relacionamentos](assets/AlfasExtESDP.png)

*Alfas da extensão ESDP e os relacionamentos estabelecidos entre eles. Fonte: Elaborado pelo autor (adaptado de Jacobson, Meyer e Soley (2012)).*

---

🔼 [[Voltar para Kernel ESDP|ESDP-Kernel]] ➡️ [[Próximo: Alfa Implantação|Alfa-Implantação]]
