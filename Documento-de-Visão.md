# **\<ACPP\> -**

# **Automatização do Controle de Processos de Perícia**

# **Documento de Visão**

**Histórico de Revisões**

| **Data** | **Versão** | **Descrição** | **Autor** |
| --- | --- | --- | --- |
| 15/10/2022 | 1 | Criação da Primeira Versão do Doc. | Thiago Guimarães |
|
 |
 |
 |
 |
|
 |
 |
 |
 |
|
 |
 |
 |
 |
|
 |
 |
 |
 |
|
 |
 |
 |
 |

**Índice**

**1**** INTRODUÇÃO **** 4**

**1.1**** Objetivo **** 4**

**1.2**** Escopo **** 4**

**1.3**** Fora do Escopo **** 4**

**1.4**** Definições, Acrônimos, e Abreviações **** 4**

**1.5**** Referências **** 4**

**2**** CONTEXTO DO NEGÓCIO **** 4**

**2.1**** Relato do Problema **** 4**

**2.2**** Processo de Negócio **** 4**

**2.3**** Riscos Identificados **** 5**

**3**** STAKEHOLDERS DO PROJETO **** 5**

**3.1**** Papéis e Responsabilidades **** 5**

**3.2**** Relação dos Stakeholders **** 5**

**4**** CARACTERÍSTICAS DO PRODUTO **** 6**

**5**** RESTRIÇÕES **** 6**

**5.1**** Linguagens de Programação **** 6**

**5.2**** Padrões de Desenvolvimento **** 7**

**5.3**** Requisitos Não Funcionais **** 7**

- **INTRODUÇÃO**

_Segue abaixo um artefato importante que foi gerado em conversa com o Cliente do sistema_

- **Objetivo**

_O objetivo deste projeto é desenvolver um software que seja capaz de auxiliar nos processos de negócio existentes dentro de um escritório que realiza perícias para o governo do Estado e as diferentes movimentações que ocorrem em cima desses processos jurídicos que envolvem as perícias._

- **Escopo**

_Este projeto irá automatizar apenas a parte de controle e acompanhamento desses processos judiciais._

- **Fora do Escopo**

_Está fora do escopo do projeto automatizar etapas que seriam mais tecnologicamente robustas, como por exemplo uma otimização de rotas, pessoas e tempo na etapa de agendamento das visitas presenciais._

- **Definições, Acrônimos, e Abreviações**

_ **Laudista** _ _é quem realiza a visita para a perícia e gera um laudo em cima disso._

_ **Perito** _ _é o gerente dos laudistas que valida e supervisiona os laudistas. Também pode atuar como um laudista, a depender do processo jurídico em questão._

_ **ADM do Perito** _ _é a pessoa que realiza justamente esse controle de processos e faz a otimização do agendamento dos laudistas e perito._

_ **Processo Judicial** _ _é o processo em si que será entidade principal para execução das atividades do processo de negócio em questão - não confundir com um processo de negócio._

- **CONTEXTO DO NEGÓCIO**
- **Relato do Problema**

O problema consiste em uma grande necessidade de uma série de processos manuais, principalmente no consumos de sistemas externos para a população de uma planilha além de ter que delegar tais processos de forma manual, ou seja, passando de planilha em planilha o processo jurído em questão.

Numa primeira versão, é esperado que com a planilha central de controle, o sistema consiga permitir que o ADM do Perito faça as delegações em diante via software e o fluxo que segue a partir daqui seja todo via software.

Num segundo momento, é esperado que a própria planilha de controle inicial seja substituída pelo software, ou seja, o ADM apenas tenha que checar uma tela com as atualizações geradas pelas plataformas jurídicas.

- **Processo de Negócio**

O processo de negócio consiste no recebimento de processos jurídicos em que são necessárias perícias e a realização de tais perícias e uma posterior validação dos laudos dessas períciais junto do tribunal. O fluxo principal consiste em: **recebimento de um novo processo judicial --\> a realização do pagamento desse processo judicial --\> o processo de perícia desse processo judicial --\> geração do laudo --\> protocolação do laudo para o tribunal**

- **Riscos Identificados**

A tabela a seguir apresenta os riscos identificados nessa etapa. Vale ressaltar que a relação de riscos do projeto deve ser revisitada durante todas as etapas do mesmo.

| **Descrição do Risco** | **Possível Solução** | **Probabilidade** | **Impacto** |
| --- | --- | --- | --- |
| Não adesão por parte dos envolvidos no processo de negócio | Melhoria de Interface e estímulo maior para a utilização do software | média | médio |
|
 |
 |
 |
 |
|
 |
 |
 |
 |
|
 |
 |
 |
 |
|
 |
 |
 |
 |
|
 |
 |
 |
 |
|
 |
 |
 |
 |
|
 |
 |
 |
 |
|
 |
 |
 |
 |
|
 |
 |
 |
 |
|
 |
 |
 |
 |

- **STAKEHOLDERS DO PROJETO**
- **Papéis e Responsabilidades**

| **Papel** | **Responsabilidades** |
| --- | --- |
| Cliente | - Fornecer Feedback sobre o sistema- Fornecer informações sobre o processo de negócio em questão- Aprovar ou Não o sistema |
| Product Owner | - Definir o escopo do sistema;- Representar o cliente no desenvolvimento do projeto- Gerencia o Backlog do Produto e priorização- Participar em conjunto com o time ágil para definição sprint a sprint do que será feito |
| Time Ágil | - Especificar requerimentos do sistema- Especificar protótipos de tela do sistema- Implementar os requisitos e protótipos de tela do sistema |
| Scrum Master | - Guiar o time ágil- Remover impedimentos ao longo do processo de Desenvolvimento- Fornecer Status ao Longo do processo de desenvolvimento sobre o projeto |
|
 |
 |
|
 |
 |

- **Relação dos Stakeholders**

|
 |
 |
| --- | --- |
| **Nome do Profissional** | **Papel** |
| Pedro Boechat | Scrum Master; Time Ágil |
| Thiago Guimarães | Product Owner; Time Ágil |
| Guilherme Bergman | Time Ágil |
| Priscilla Mendonça (externo a UFRJ) | Cliente |
|
 |
 |
|
 |
 |
|
 |
 |

- **CARACTERÍSTICAS DO PRODUTO**

**Controle / Central do ADM**

- **Listagem de atualizações de Processos** : O Adm precisa ser capaz de ver todas as atualizações de processos.
- **Definição do estado de um processo** : O Adm precisa ser capaz de definir para qual estado o processo deve seguir.

**Controle / Delegação de Processos do ADM**

- **Delegar a perícia de um processo com local e data para um laudista** : O adm precisa ser capaz de delegar uma perícia com local e data para um laudista em questão.

**Controle / Central do Laudista**

- **Listagem de processos** : O laudista precisa saber quais processos jurídicos estão sobre sua jurisdição e qual o seu estado (pode ser um processo que voltou por causa de um laudo ruim)
- **Input de laudo** : O laudista precisa ser capaz de fazer upload do laudo de um respectivo processo

**\<Controle / Central do Perito**

- **Listagem de processos** : O perito precisa saber quais processos jurídicos estão esperando validação para validá-los e passá-los para protocolização.
- **Validar Laudo:** O perito precisa marcar que o laudo está validado.

**RESTRIÇÕES**

- **Linguagens de Programação**

A linguagem de programação utilizada será o JAVA e o sistema deverá rodar nos principais navegadores do mercado.

- **Padrões de Desenvolvimento**

A aplicação será desenvolvida de acordo com a arquitetura da plataforma AgileKIP.

- **Requisitos Não Funcionais**

Como tratam-se de dados jurídicos, é preciso que o sistema armazene os dados em um local de alta segurança para que tais dados jurídicos não sejam roubados facilmente.