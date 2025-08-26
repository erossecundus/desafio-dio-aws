# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 26/08/2025

Empresa: Abstergo Industries

Responsável: Eros Secundus Canto

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado por **Eros Secundus Canto**. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

### Etapa 1:
* **Amazon EC2 com Auto Scaling e Elastic Load Balancer (ELB)**
* **Foco da ferramenta:** Garantir escalabilidade automática e alta disponibilidade de aplicações, ajustando recursos conforme a demanda.
* **Descrição de caso de uso:** Implementar servidores virtuais EC2 para hospedar a aplicação principal da empresa, configurando Auto Scaling para aumentar/reduzir instâncias conforme a carga de acessos. O Elastic Load Balancer distribuirá automaticamente o tráfego entre as instâncias, evitando sobrecarga em apenas um servidor.

### Etapa 2:
* **Amazon RDS (Relational Database Service)**
* **Foco da ferramenta:** Reduzir custos e esforços de administração de banco de dados, oferecendo um serviço gerenciado e escalável.
* **Descrição de caso de uso:** Migrar o banco de dados atual para o RDS, utilizando instâncias otimizadas para cargas de trabalho transacionais. Dessa forma, a empresa terá backups automáticos, alta disponibilidade e replicação para leitura, diminuindo a sobrecarga da equipe de TI e garantindo maior segurança dos dados.

### Etapa 3:
* **Amazon S3 (Simple Storage Service)**
* **Foco da ferramenta:** Armazenamento seguro, durável e de baixo custo para dados estáticos.
* **Descrição de caso de uso:** Centralizar o armazenamento de arquivos, imagens de produtos e relatórios em buckets S3, utilizando políticas de versionamento e ciclo de vida para arquivar ou excluir dados antigos automaticamente. Isso reduzirá custos com armazenamento local e facilitará o acesso dos times de diferentes setores.

## Conclusão
A implementação de ferramentas na empresa **Abstergo Industries** tem como esperado **redução de custos com infraestrutura, maior escalabilidade e segurança dos dados**, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias, como mensageria (SQS/SNS) e serviços serverless (Lambda), que possam melhorar ainda mais os processos da empresa.

## Anexos
* [Guia de configuração inicial do EC2 Auto Scaling](https://docs.aws.amazon.com/pt_br/autoscaling/ec2/userguide/create-your-first-auto-scaling-group.html) e [ELB](https://docs.aws.amazon.com/pt_br/autoscaling/ec2/userguide/tutorial-ec2-auto-scaling-load-balancer.html)
* [Manual de boas práticas para RDS](https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html)
* [Políticas de versionamento](https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/Versioning.html) e [ciclo de vida no S3](https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/lifecycle-configuration-examples.html)

Assinatura do Responsável pelo Projeto:

**Eros Secundus Canto**
