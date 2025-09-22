# 💸 Gerenciamento de Custo no Azure — Marcas (Tags)

Resumo prático de como **tags** ajudam a organizar recursos e **atribuir custos** no Azure, além de visão geral das **calculadoras de Custos e TCO**.

---

## 🏷️ O que são Tags
- Fornecem **metadados** aos recursos do Azure.  
- Organizam recursos em uma **taxonomia lógica**.  
- Consistem em **par nome–valor**.  
- Muito úteis para **cobrança** (showback/chargeback) e relatórios.  
- **Não obrigatórias** e **não são herdáveis por padrão** (use **Azure Policy** para padronizar/propagar).

---

## ✅ Boas práticas
- Defina um **vocabulário padrão** (chaves e valores permitidos).
- Exija tags **mínimas** (ex.: `CostCenter`, `Environment`, `Owner`, `Project`).  
- Valide com **Azure Policy** (deny/append) e **iniciativas** por assinatura.  
- Aplique tags **no provisionamento** (Bicep/ARM, Terraform, DevOps pipelines).  
- Revise periodicamente e **corrija desvios** (políticas de *remediation*).  

---

## 🧭 Modelo de taxonomia (exemplo)
| Tag         | Finalidade                               | Exemplo de valor              |
|-------------|-------------------------------------------|-------------------------------|
| CostCenter  | Rateio e controle orçamentário            | `CC-1234`                     |
| Environment | Separar estágios                          | `dev` \| `test` \| `prod`     |
| Project     | Vincular a iniciativas/projetos           | `ClubCoffee`                  |
| Owner       | Responsável pelo recurso                  | `jarbas.benedito`             |
| Department  | Unidade organizacional                    | `SITEC`                       |
| DataClass   | Classificação de dados                    | `Pública` \| `Confidencial`   |

---

## 📊 Usando tags em custos
- Em **Cost Management + Billing**: filtre/agruppe por tags para **relatórios**, **orçamentos** e **alertas**.  
- Crie **views** separadas por `CostCenter`, `Project` ou `Environment`.  
- Padronize nomes/valores para **comparabilidade** entre assinaturas e escopos.

---

## 🛡️ Padronização com Azure Policy
- **Deny** recursos **sem** tags obrigatórias.  
- **Append** para **inserir** tags padrão automaticamente.  
- **Modify/Remediate** para corrigir recursos existentes.

---

## ⚠️ Observações
- Tags não substituem RBAC, mas **facilitam governança e FinOps**.  
- Nem todos os **itens faturáveis legados** aceitam tags; priorize recursos modernos.  
- Coerência > quantidade: **menos tags, mais consistentes**.

---

## 🧮 Calculadora de Custos do Azure (Pricing Calculator)
- **Objetivo:** estimar custo mensal por **recurso/serviço** (VMs, Storage, Bandwidth, Databases, etc.).  
- **Como usar:** selecione **região**, **SKU/tamanho**, **camada** (ex.: Hot/Cool/Archive), **redundância** (LRS/ZRS/GRS), **horas/mês** e opções como **Azure Hybrid Benefit**, **Reservas (1/3 anos)** e **Savings Plan**.  
- **Saídas:** detalhamento por item, total estimado, possibilidade de **salvar/compartilhar** a estimativa ou **exportar**.  
- **Dicas FinOps:** simule **picos** e **autoscaling**, compare **regiões**, escolha discos adequados (Std/Premium), considere **egresso de dados** e **suporte**.

---

## 🏗️ Calculadora de TCO (Total Cost of Ownership)
- **Objetivo:** comparar **on-premises vs Azure** em horizonte multi-anual (tipicamente **3 anos**).  
- **Entradas:** quantidade/tipo de **servidores**, **armazenamento** (TB), **tráfego**, **licenças**, **mão de obra**, **energia**, **resfriamento**, **espaço físico** e **depreciação**.  
- **Premissas:** permite considerar **Azure Hybrid Benefit**, preços de energia locais, taxas de crescimento e **substituição de hardware**.  
- **Saídas:** comparação **CapEx vs OpEx**, economia potencial, **payback** e gráficos de tendência.  
- **Boas práticas:** inclua custos “ocultos” (manutenção, downtime, garantia), **resiliência** (redundância/regiões) e **backup** para refletir a operação real.

> **Nota:** As calculadoras fornecem **estimativas**. Valide com **Cost Management + Billing**, **orçamentos/alertas** e políticas de **tags** para controle contínuo.
