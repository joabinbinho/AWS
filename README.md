RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS
Data: 30 de Janeiro de 2026 Empresa: Abstergo Industries Responsável: Joás Ferreira

Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Joás Ferreira. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1: - Nome da ferramenta: AWS Compute Optimizer

Foco da ferramenta: Redução de desperdício por superprovisionamento (Right-sizing).

Descrição de caso de uso: Utilizar aprendizado de máquina para analisar o histórico de uso das instâncias EC2 da Abstergo. A ferramenta identificará servidores que estão com recursos sobrando (ex: CPU ociosa) e recomendará a mudança para tipos de instâncias menores e mais baratas, reduzindo o custo sem afetar a performance da aplicação farmacêutica.

Etapa 2: - Nome da ferramenta: AWS Budgets

Foco da ferramenta: Controle orçamentário e alertas de gastos.

Descrição de caso de uso: Configurar orçamentos personalizados para cada departamento da Abstergo (Pesquisa, Produção, Administrativo). Caso o gasto projetado ultrapasse o limite definido, o sistema envia alertas automáticos via e-mail ou SNS, permitindo que a equipe de TI interrompa recursos desnecessários antes que a fatura do mês seja fechada.

Etapa 3: - Nome da ferramenta: Amazon S3 Intelligent-Tiering

Foco da ferramenta: Otimização automática de custos de armazenamento.

Descrição de caso de uso: Aplicar esta classe de armazenamento aos dados de pesquisas clínicas e registros históricos. O serviço move automaticamente os arquivos que não são acessados há mais de 30 dias para uma camada de acesso infrequente (mais barata). Se um pesquisador precisar do dado meses depois, ele é movido de volta para a camada de alta performance sem custos de recuperação, garantindo economia sem esforço manual.

Conclusão
A implementação de ferramentas na empresa Abstergo Industries tem como esperado a redução significativa da fatura mensal através do ajuste de recursos ociosos, controle rígido de teto de gastos e automação do ciclo de vida de dados, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias, como Instâncias Spot, que possam melhorar ainda mais os processos da empresa.

Anexos
Planilha de projeção de economia mensal (Estimate vs. Actual)

Guia de boas práticas para marcação de recursos (Tagging Policy)

Manual de configuração de alertas do AWS Budgets

Assinatura do Responsável pelo Projeto:

Joás Ferreira
