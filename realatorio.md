# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

---

### Informações Gerais
*   **Data:** 12 de maio de 2026
*   **Empresa:** Abstergo Pharmacies (Divisão de Varejo Farmacêutico)
*   **Responsável:** Vitor de Souza Vieira

---

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Pharmacies**, realizado por **Vitor de Souza Vieira**. O objetivo do projeto foi elencar **3 serviços AWS** com a finalidade de realizar a diminuição de custos operacionais e de infraestrutura de forma imediata, otimizando o orçamento de TI da rede de farmácias.

---

## Descrição do Projeto

O projeto de implementação foi focado em eliminar o desperdício de recursos e automatizar a gestão financeira da nuvem. As etapas são descritas abaixo:

### Etapa 1
> **Nome da ferramenta:** `AWS Compute Optimizer`
> 
> **Foco da ferramenta:** Otimização de custos de computação (*Right-sizing*).
> 
> **Descrição de caso de uso:** A rede de farmácias utilizava instâncias EC2 superdimensionadas para hospedar o sistema de gestão de vendas (PDV). O Compute Optimizer analisou o histórico de utilização e recomendou a redução do tipo de instância para modelos menores e mais baratos, mantendo a performance e gerando uma economia imediata de aproximadamente **25%** na conta de computação.

### Etapa 2
> **Nome da ferramenta:** `Amazon S3 Intelligent-Tiering`
> 
> **Foco da ferramenta:** Automação de custos de armazenamento de objetos.
> 
> **Descrição de caso de uso:** Farmácias precisam armazenar scans de receitas médicas e notas fiscais por longos períodos. O Intelligent-Tiering foi implementado para mover automaticamente arquivos que não são acessados há mais de 30 dias para camadas de armazenamento de baixo custo (*Archive Instant Access*), sem intervenção manual e sem impactar a disponibilidade caso uma auditoria seja necessária.

### Etapa 3
> **Nome da ferramenta:** `Amazon EC2 Spot Instances`
> 
> **Foco da ferramenta:** Execução de cargas de trabalho flexíveis com baixo custo.
> 
> **Descrição de caso de uso:** Para o processamento diário de grandes volumes de dados de inventário e análise de tendências de vendas (BI) que ocorre durante a madrugada, substituímos as instâncias On-Demand por instâncias Spot. Como essas tarefas são tolerantes a interrupções, conseguimos uma redução de até **70%** no custo desse processamento específico.

---

## Conclusão

A implementação das ferramentas na **Abstergo Pharmacies** tem como resultado esperado a redução drástica do desperdício de recursos e a redução da fatura mensal da AWS, o que aumentará a eficiência financeira e a lucratividade da empresa. 

Recomenda-se a continuidade da utilização das ferramentas implementadas e a configuração de **AWS Budgets** para monitorar e alertar sobre variações de custos em tempo real.

---

## Anexos

**Assinatura do Responsável pelo Projeto:**

*Vitor de Souza Vieira*
