# Data Architectures — MBA em Engenharia de Dados | FIAP

**Disciplina:** Data Warehouse, Lakehouse & Data Mesh<br>
**Professor:** Arthur Menezes de Almeida<br>
**Instituição:** FIAP<br>

## Autores

Alef Anderson Fernandes Clarindo da Silva <br>
Ademir Franco de Brito <br>
Fátima Beatriz Pinheiro Rodrigues <br>
Jean Felipe dos Santos Ertzogue <br>
Luiz Adelar Soldatelli Neto <br>
Ricardo de Lima Peixoto <br>

---

## Sobre o Projeto

Este repositório reúne a entrega prática da disciplina de **Data Warehouse, Lakehouse & Data Mesh** do MBA em Engenharia de Dados da FIAP. O trabalho consiste em um estudo de caso aplicado para o **Maria Bank**, uma instituição financeira fictícia em fase de expansão, cujo desafio central é a reestruturação completa de sua estratégia de dados.

O objetivo é propor uma arquitetura moderna, escalável e orientada a dados que resolva os problemas de fragmentação informacional do banco e viabilize sua estratégia de crescimento multiproduto.

---

## Estudo de Caso: Maria Bank

### Contexto e Diagnóstico

O Maria Bank opera com um ecossistema tecnológico baseado em **Oracle** e **Azure**, porém sua gestão da informação ocorre de forma fragmentada. O cenário é caracterizado por **silos de dados**, onde informações de clientes, transações e produtos residem em ambientes isolados, impedindo a consolidação de uma *Single Source of Truth* (Fonte Única da Verdade).

A ausência de uma liderança de dados dedicada resultou em uma arquitetura mantida por engenheiros de software, cujo foco natural está na disponibilidade dos sistemas e não na inteligência e curadoria dos dados. Essa condição cria barreiras diretas para a oferta personalizada de produtos e para a análise de risco integrada em tempo real.

### Objetivo Estratégico

Propor a reestruturação da estratégia de dados do Maria Bank através da implementação de uma **Modern Data Stack** baseada na arquitetura de **Data Lakehouse** dentro do ecossistema Azure, realizando a transição de um modelo de dados reativo e isolado para uma plataforma proativa, capaz de unificar fluxos de **streaming** (transações) e **batch** (faturamento) sob uma governança centralizada.

---

## Estratégia de Arquitetura de Dados

### Data Lakehouse

A arquitetura central proposta é o **Data Lakehouse**, que unifica em uma única plataforma a flexibilidade e o baixo custo de armazenamento de um *Data Lake* com o alto desempenho, a governança e a consistência transacional de um *Data Warehouse*.

Para o Maria Bank, o Lakehouse resolve o problema dos silos ao eliminar a necessidade de manter sistemas distintos e complexos processos de sincronização entre dados brutos e dados processados. A plataforma suporta tanto o fluxo contínuo de transações em tempo real (streaming) quanto processamentos massivos de fechamento de faturas (batch), garantindo que cientistas de dados e analistas de BI trabalhem sobre a mesma base de ativos.

### Arquitetura Medalhão

Para garantir a qualidade e a confiabilidade da informação, a plataforma é estruturada seguindo a **Arquitetura Medalhão**, que organiza o processamento em estágios lógicos de refinamento:

| Camada | Nome | Descrição |
|--------|------|-----------|
| Bronze | Dados Brutos | Landing Zone. Dados originários do Oracle e transações via Azure Event Hub armazenados em formato original. Histórico imutável que permite reprocessamentos sem perda de informação. |
| Silver | Dados Confiáveis | Camada de limpeza, normalização e integração. Transações financeiras validadas e cruzadas com dados cadastrais, gerando uma visão limpa para análises exploratórias. |
| Gold | Dados de Negócio | Dados agregados e prontos para consumo final. Regras de negócio aplicadas para alimentar painéis de Power BI e suportar decisões estratégicas. |

### Delta Lake

O diferencial técnico da estratégia reside no uso do **Delta Lake** como camada de armazenamento, que provê:

- **Transações ACID** (Atomicidade, Consistência, Isolamento e Durabilidade): garante que falhas durante o processamento não gerem dados parciais ou corrompidos, mantendo a integridade absoluta de saldos e faturas.
- **Time Travel**: permite consultar o estado dos dados em qualquer ponto do passado, funcionalidade crítica para auditorias financeiras e conformidade com normas regulatórias do setor bancário.

---

## Modern Data Stack

A solução baseia-se nos princípios da **Modern Data Stack (MDS)**: modular e operada em nuvem (*cloud-first*). Essa modularidade permite que componentes individuais sejam atualizados ou substituídos conforme a evolução do negócio, sem necessidade de reformular toda a infraestrutura.

### Componentes Técnicos

| Componente | Serviço | Função |
|------------|---------|--------|
| Ingestão Streaming | Azure Event Hubs | Captura de transações financeiras em alta velocidade em tempo real |
| Ingestão Batch | Azure Data Factory / Databricks Connectors | Integração de dados históricos e de faturamento do Oracle on-premises |
| Processamento | Azure Databricks (Spark) | Motor central de transformação e limpeza de dados entre as camadas Medalhão |
| Consumo e Exploração | Azure Synapse Analytics | Interface SQL de alto desempenho para analistas e cientistas de dados via Serverless SQL pools |
| Orquestração | Apache Airflow | Agendamento, gerenciamento de dependências entre pipelines e monitoramento com alertas automáticos |
| Visualização | Power BI | Painéis estratégicos consumindo dados da camada Gold |

---

## Estratégia de Negócio

### Visão 360° do Cliente e Multiprodutos

A arquitetura proposta elimina os silos informacionais e confere ao banco uma **Visão 360° do Cliente** ao unificar histórico de transações em tempo real com dados financeiros e cadastrais na camada Gold. Isso permite:

- Identificar padrões de consumo de forma transversal entre produtos;
- Disparar ofertas personalizadas (ex.: produto de investimento ou seguro) no momento exato da necessidade do cliente, a partir do comportamento de uso do cartão de crédito;
- Aumentar o **LTV** (Lifetime Value) e a fidelização por meio de experiências relevantes.

### Small Data: Qualidade sobre Volume

Como instituição recém-criada, o Maria Bank ainda não possui o volume massivo de dados característico de cenários de Big Data. A estratégia, portanto, foca no conceito de **Small Data**, priorizando:

- **Curadoria de precisão**: dados na camada Silver perfeitamente limpos e normalizados;
- Extração de insights valiosos mesmo de amostras menores;
- Decisões baseadas em evidências concretas sem aguardar acumulação massiva de dados.

### Inteligência Antecipatória e Transfer Learning

Para acelerar a maturidade analítica desde o início da operação, a arquitetura suporta **Transfer Learning** (Aprendizagem por Transferência). Modelos pré-treinados em grandes conjuntos de dados do setor financeiro global são ajustados (*fine-tuning*) com os dados específicos do Maria Bank, permitindo:

- Serviços personalizados e modelos de risco sofisticados desde o "dia zero da implantação";
- Compensar a falta de histórico longo com tecnologia de ponta, colocando o banco em pé de igualdade com instituições tradicionais.

> **Nota Técnica:** A Inteligência Antecipatória é um campo interdisciplinar que combina Análise Preditiva, *Strategic Foresight* (Prospecção Estratégica) e Ciência de Dados. Ao contrário da inteligência descritiva, que foca no "o que aconteceu", a inteligência antecipatória foca no "o que poderá acontecer e como devemos agir".

---

## Modelo Organizacional e Cultura de Dados

### Governança e Liderança: Chief Data Officer

A ausência de liderança de dados é um dos fatores críticos da desorganização atual. A proposta inclui a criação da cadeira de **Chief Data Officer (CDO)**, com papel estratégico de transformar dados em ativos de negócio. O CDO será o guardião da Governança de Dados, estabelecendo políticas de privacidade, segurança e conformidade, e garantindo que a visão de *Single Source of Truth* seja mantida.

### Especialização do Time de Dados

A proposta prevê a formação de um time especializado, substituindo o modelo atual onde a infraestrutura de dados é mantida por engenheiros de software:

| Papel | Responsabilidade |
|-------|-----------------|
| Data Engineers | Construção e manutenção dos pipelines de ingestão; garantia de integridade nas camadas Bronze e Silver |
| Analytics Engineers | Refinamento de dados da camada Silver para a Gold; aplicação de regras de negócio e otimização para BI |
| Data Analysts | Extração de inteligência da camada Gold; tradução de dados em decisões estratégicas via Power BI |
| Data Scientists | Análises avançadas; desenvolvimento e ajuste de modelos de Small Data e Transfer Learning |

### Evolução para Data Mesh

O modelo organizacional evoluirá para os princípios de **Data Mesh**, tratando o dado como **"Dado como Produto"** (*Data as a Product*):

- Cada unidade de negócio (ex: time de Cartões, time de Investimentos) torna-se "dona" de seus domínios de dados, responsável pela qualidade e disponibilização;
- O time central de dados atua como provedor de plataforma (*Self-Service Infrastructure*), fornecendo ferramentas e padrões;
- Os domínios ganham agilidade para inovar e lançar novos produtos financeiros baseados em dados próprios e compartilhados.

---

## Tecnologias e Servicos

- Microsoft Azure (Event Hubs, Data Factory, Databricks, Synapse Analytics)
- Apache Spark
- Apache Airflow
- Delta Lake
- Power BI
- Oracle (sistema legado de origem)

---

## Conclusão

A proposta de modernização da estratégia de dados do Maria Bank representa uma transformação operacional e estratégica da instituição. A migração de um modelo fragmentado para uma arquitetura de **Data Lakehouse** nativa em Azure estabelece as fundações necessárias para escalar a operação e consolidar a visão multiproduto.

Os resultados esperados são:

- **Single Source of Truth**: integridade absoluta tanto para transações em tempo real quanto para processos de fechamento de fatura;
- **Agilidade analítica**: aceleração do *time-to-market* de novas soluções financeiras;
- **Maturidade organizacional**: estrutura de dados capaz de extrair valor mesmo em cenários de Small Data;
- **Crescimento sustentável**: evolução para Data Mesh preparando o banco para escalar sem criar novos gargalos centralizados.

A nova estratégia posiciona o Maria Bank como uma instituição verdadeiramente **Data-Driven**, com capacidade de antecipar necessidades dos clientes por meio de uma visão 360° e agilidade para tomar decisões baseadas em evidências analíticas.

---

## Licenca

Este repositório tem fins exclusivamente academicos e de portifólio profissional.
