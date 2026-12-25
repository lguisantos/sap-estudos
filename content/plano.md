# Plano de estudos

A sequência principal de estudo está em `content/trilhas.json` (trilhas MM e SD, do júnior ao
consultor). Toda sexta o Claude escreve a próxima etapa pendente de cada trilha. Este plano guarda
os temas de atualidades e as ideias para novas etapas.

O Claude segue este plano nas edições semanais. Marque `[x]` ao publicar e acrescente
temas novos quando o mercado trouxer algo relevante.

## Trilha funcional
- [x] Joule e agentes de IA nos processos (2026-10-30)
- [ ] Universal Journal na prática: relatórios de margem com ACDOCA e CO-PA por contas
- [ ] Central Finance e SAP S/4HANA Finance para grupos
- [x] Reforma tributária brasileira (IBS/CBS) no S/4HANA: o que muda no fiscal (2026-11-20)
- [ ] Reforma tributária em 2027: CBS efetiva, fim de PIS/COFINS e regras de crédito no SAP
- [x] Advanced ATP e gestão de disponibilidade em vendas (2026-12-18)
- [ ] Gestão de armazém: EWM embarcado x decentralizado
- [ ] RISE with SAP e GROW with SAP: modelos de contratação e impacto em projetos
- [x] Fim da manutenção do ECC: prazos e caminhos de migração (2026-12-04)
- [ ] Signavio e mineração de processos no fit-to-standard
- [ ] Ariba e integração de compras com o S/4HANA

## Trilha técnica
- [x] Joule for Developers no ABAP Cloud (2026-10-30)
- [x] Clean core: níveis A–D e contratos de liberação C0–C3 (2026-11-27)
- [x] CDS view entities: associações, anotações e controle de acesso (DCL) (2026-12-11)
- [x] RAP com draft: ciclo de vida, ações, determinations e side effects (2026-12-25)
- [ ] RAP eventos de negócio e integração com SAP Event Mesh
- [ ] ABAP SQL moderno e performance no HANA (code pushdown, AMDP)
- [ ] Fiori Elements: anotações UI e Flexible Programming Model
- [ ] SAP Integration Suite: iFlows, APIs e substituição de PI/PO
- [ ] ABAP Unit com test doubles (CDS e SQL test environment)
- [ ] abapGit, gCTS e CI/CD para ABAP
- [ ] SAP Build Code e CAP: quando sair do ABAP

## Processos por módulo
Publicados em 2026-10-30: MM (16) e SD (15). Próximos candidatos:
- [x] MM: compra de serviços com folha de registro de serviço (lean services) — guia-mm-servicos (2026-12-04)
- [ ] MM: avaliação de material, reavaliação de preço e Material Ledger (conceito coberto no guia-mm-avaliacao em 2026-11-20; falta o processo de fechamento com custo real)
- [ ] MM: cockpit de compras centralizadas (Central Procurement)
- [ ] SD: determinação de mensagens (Output Management com BRF+)
- [x] SD: faturamento intercompany — guia-sd-intercompany (2026-12-04); falta detalhar a solução fiscal brasileira entre CNPJs
- [ ] SD: acordos de bônus com contratos de condição (Settlement Management)
- [ ] FI e CO: mesmos moldes, quando os de MM e SD estiverem revisados

## EWM
Trilha criada em 2026-11-19 (24 etapas, 6 níveis). Publicados: 4 guias (visão geral, estrutura,
dados mestres, integração) e 8 processos (recebimento, armazenagem, expedição, monitor, movimentações,
ondas, reabastecimento, inventário). As 8 etapas "em breve" estão no `trilhas.json`, na ordem de estudo.


## Etapas das trilhas publicadas
- 2026-11-20: guia-mm-avaliacao (MM), guia-sd-determinacoes (SD), guia-ewm-tarefas-ordens (EWM).
- 2026-11-27: guia-mm-fechamento (MM), guia-sd-fechamento (SD), proc-ewm-09-qualidade (EWM).
- 2026-12-04: guia-mm-servicos (MM), guia-sd-intercompany (SD), proc-ewm-10-producao (EWM).
- 2026-12-11: guia-mm-customizing (MM), guia-sd-customizing (SD), proc-ewm-11-devolucoes (EWM).
- 2026-12-18: guia-mm-investigar (MM), guia-sd-investigar (SD), proc-ewm-12-cross-docking (EWM).
- 2026-12-25: guia-mm-projeto (MM), guia-sd-projeto (SD), guia-ewm-customizing (EWM).

## Próximos passos (proposta de 2026-12-25)
As trilhas MM e SD foram concluídas; na EWM faltam guia-ewm-investigar e guia-ewm-projeto.
A partir de 2027-01-08, as trilhas MM e SD não têm etapa pendente. Proposta para decidir com o Lucas:
- Nova trilha FI (contas a pagar/receber, razão, fechamento) — conecta com MIRO, VF01 e GR/IR já estudados.
- Ou aprofundar MM/SD em nível consultor: Material Ledger e custo real, Central Procurement, Credit Management, SD com faturamento avançado (BRF+ e output management).
- Enquanto não houver decisão, voltar a duas edições semanais (funcional + técnica) nas semanas sem etapa.
