# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 11/02/2026
**Empresa:** Abstergo Industries 
**Responsável:** Keven Godinho Pereira

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado por **Keven Godinho Pereira**. O objetivo do projeto foi elencar 3 serviços AWS com a finalidade de realizar a diminuição de custos imediatos e aumentar a escalabilidade da rede de farmácias.

## Descrição do Projeto
O projeto de implementação foi focado em substituir a infraestrutura física local (On-premises) por soluções de nuvem que seguem o modelo de "pagamento por uso". As etapas são descritas abaixo:

### Etapa 1: 
- **Nome da ferramenta:** Amazon S3 (Simple Storage Service)
- **Foco da ferramenta:** Armazenamento de objetos seguro e de baixo custo.
- **Descrição de caso de uso:** Armazenamento de backups de receitas médicas digitalizadas e registros de cupons fiscais. Utilizando as políticas de ciclo de vida (S3 Lifecycle), documentos antigos são movidos automaticamente para camadas de arquivamento (Glacier), reduzindo o custo de armazenamento em até 90% comparado a servidores físicos.

### Etapa 2: 
- **Nome da ferramenta:** Amazon RDS (Relational Database Service)
- **Foco da ferramenta:** Banco de dados relacional gerenciado.
- **Descrição de caso de uso:** Centralização dos dados de estoque e vendas de todas as unidades da farmácia. O RDS elimina a necessidade de um administrador de banco de dados (DBA) para tarefas manuais como backups e patches de segurança, além de permitir o desligamento de instâncias em horários de baixo movimento (como madrugadas) para economizar recursos.

### Etapa 3: 
- **Nome da ferramenta:** AWS Lambda
- **Foco da ferramenta:** Computação Serverless (Sem servidor).
- **Descrição de caso de uso:** Processamento de validação de convênios e programas de fidelidade no momento do checkout. Em vez de manter um servidor ligado 24/7 apenas para essa função, o código é executado apenas quando o atendente solicita a consulta, cobrando apenas pelos milissegundos de processamento utilizados.

## Conclusão
A implementação de ferramentas na empresa **Abstergo Industries** tem como esperado a **redução drástica de gastos com manutenção de hardware, eliminação de ociosidade de servidores e maior agilidade no atendimento ao cliente**, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias, como o [AWS Cost Explorer](https://aws.amazon.com), para monitorar a economia em tempo real.

## Anexos

- [Calculadora de TCO da AWS](https://calculator.aws)
- Plano de Migração de Dados
- Documentação de Políticas de Retenção S3

**Keven Godinho Pereira**  
*Keven Godinho Pereira*
