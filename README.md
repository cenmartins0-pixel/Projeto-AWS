# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 15/01/2026
Empresa: Abstergo Industries
Responsável: Carlos Eduardo Nogueira Martins

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Carlos Eduardo Nogueira Martins. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos especí­ficos. A seguir, serão descritas as etapas do projeto:

Etapa 1:
- Amazon EC2 (Elastic Compute Cloud)
- Execução das aplicações de negócio, APIs, sistemas ERP, WMS (Warehouse Management System) e integrações com parceiros/logística.
- Vantagens: escalabilidade horizontal e vertical; total controle do sistema operacional e aplicações; integração com Auto Scaling e Load Balancer; atende sistemas legados comuns no setor farmacêutico; e compatível com arquiteturas multi-tier (web, app, banco). Será o backend do sistema de pedidos, faturamento, rastreamento de lotes e controle de estoque.

Etapa 2:
- Amazon RDS (Relational Database Service)
- Armazenamento estruturado de dados críticos: pedidos, clientes, notas fiscais, rastreabilidade de medicamentos, validade e lotes.
- Vantagens: compatível com PostgreSQL e MySQL; alta disponibilidade (Multi-AZ); backup automático e recuperação de desastres; Patches e manutenção automatizados; e conformidade com requisitos de auditoria e integridade de dados. Será o banco transacional do ERP farmacêutico.

Etapa 3:
- Amazon S3 (Simple Storage Service)
- Armazenamento de arquivos, documentos e dados não estruturados.
- Vantagens: Armazenamento altamente durável; escala praticamente ilimitada; ideal para documentos regulatórios, notas fiscais XML, laudos, logs e relatórios; classes de armazenamento otimizadas para custo (Standard, Intelligent-Tiering, Glacier); e integração com políticas de retenção e compliance. Esta ferramenta permitirá armazenar documentos exigidos pela ANVISA, Logs de auditoria e relatórios de distribuição e compliance.


## Conclusão
A implementação de ferramentas na empresa Abstergo Industries tem como esperado requisitos de segurança, disponibilidade e escalabilidade, além de servir como base para evoluções futuras (microserviços, analytics, IA, compliance), o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.


Assinatura do Responsável pelo Projeto:

Carlos Eduardo Nogueira Martins
