# Sistema de Controle de Disponibilidade do CBMES

## 1 - GESTÃO DE REQUISITOS

### 1.1	- Apresentação da Necessidade do Projeto

O Corpo de Bombeiros Militar do Espírito Santo buscando melhoria no controle de disponibilidade de Recursos Operacionais em tempo real, busca o desenvolvimento de um sistema para executar tarefas relativas ao gerenciamento de viaturas, pessoas e equipamentos. Este documento irá apresentar a documentação do sistema para a implementação de um controle de Disponibilidade de pessoas, equipamentos e viaturas visando o controle em tempo real de utilização destes. O sistema tem por propósito disponibilizar em tempo real a situação de efetivo materiais e viaturas para subsidiar a tomada de decisões em casos de eventos de grande vulto (grandes incêndios, desabamentos, fortes chuvas, enchentes etc) na formação do Sistema de Comando de Incidentes (SCO) - estrutura não convencional durante o atendimento rotineiro - baseado nas informações que são atualizadas diariamente pelas equipes ao assumirem o serviço, pelos almoxarifes das unidades e pela diretoria de operações. Após implementado o sistema permitira uma resposta mais rápida aos eventos, através da composição e gerenciamento dos recursos operacionais otimizados pelo sistema e em tempo real.

### 1.2	- Especificação dos Requisitos

O Corpo de Bombeiros Militar do Estado do Espírito Santo - CBMES, após reestruturação interna, necessita de um sistema interno eficaz para gerenciar pessoas, materiais e viaturas durante o acontecimento de uma grande ocorrência emergencial que fuja do modelo rotineiro de atendimento. É necessário realizar os controles de acordo com as alocações em Unidades Operacionais e para seu cadastro é necessário informar o Nome da Unidade, Localização, e as informações de Nome, Posto e Telefone tanto do Comandante quanto do Subcomandante. 

Uma Unidade Operacional possui pessoas, viaturas e materiais que podem compor um Recurso Operacional. Para cadastrar uma Pessoa deve-se informar o Número Funcional, Nome, Posto/Graduação, Telefone, Especializações que possui, Categoria da Carteira de motorista, se é condutor de Veículo de Emergência e se é Operador de Viaturas. De uma viatura é necessário informar o prefixo da viatura, estado (disponível/em manutenção/cautelada/empenhada), tipo da viatura, capacidade de pessoas, tipo de combustível e lista de equipamentos que possui. De um equipamento é necessário informar seu Nome,  estado (disponível/em manutenção/cautelado/empenhado)  Marca e Descrição.

Um Recurso Operacional é cadastrado para uma unidade e pode ser composto por uma ou mais Pessoas, equipamentos e/ou viaturas. A Diretoria de Operações pode compor um ou mais Sistema de Comando de Operações (SCO) durante a ocorrência de um grande evento. Para compor o SCO a diretoria verifica dentre os Recursos Operacionais, Pessoas, Viaturas e Equipamentos de uma Unidade Operacional de sua escolha e realiza a atribuição deste Recurso apara o SCO a ser montado. Para cadastrar um 
SCO é necessário informar o Nome do Evento, Nome e telefone do Comandante, Nome e telefone responsável pela Logística.

O sistema deverá ser web para facilitar o acesso e possuir uma fácil utilização.

### 1.3	- Diagramas para exemplificar o Domínio

Apresentamos na figura abaixo diagrama de classes orientado a objetos para especificação do domínio do problema. São apresentados como objetos principais o Sistema de Comando em Operações denominado pela sigla SCO e Unidade. Estes objetos considerados principais são compostos armazenam seu efetivos, viaturas e equipamentos que diariamente compõe os Recursos Operacionais através da constituição de Equipes possuem pessoas e podem possuir viaturas e equipamentos.

Além deste gerenciamento básico é importante controlar o status em que estes recursos operacionais se encontram e com isto armazenar informações quando uma equipe é empenhada ou quando uma viatura ou equipamento encontra-se em manutenção. E com estas informações atualizadas em tempo real a Diretoria de Operações responsável por compor um SCO para um evento é capaz de realizar esta ação com tempo reduzido.

![N|Solid](https://uploaddeimagens.com.br/images/000/715/792/original/1.png?1473554631)
##### Figura 1: Diagrama com os Objetos do DomínioL

### 1.4	- Rastreabilidade dos Requisitos

#### 1.4.1 Requisitos Funcionais

| Identificador 	| Descrição                                                   	| Depende       	|
|---------------	|-------------------------------------------------------------	|---------------	|
| RF1           	| O sistema deve permitir cadastro de Pessoa                  	|               	|
| RF2           	| O sistema deve permitir o cadastro de Militar (Pessoa)      	| RF1           	|
| RF3           	| O sistema deve permitir o cadastro de Civil (Pessoa)        	| RF1           	|
| RF4           	| O sistema deve permitir cadastro de Unidade                 	|               	|
| RF5           	| O sistema deve permitir cadastro de Recurso Operacional     	| RF4           	|
| RF6           	| O sistema deve permitir cadastro de Equipes                 	| RF1, RF4, RF5 	|
| RF7           	| O sistema deve permitir o cadastro Equipamento              	| RF4, RF5      	|
| RF8           	| O sistema deve permitir cadastro de Cursos                  	|               	|
| RF9           	| O sistema deve permitir o cadastro de Viaturas              	| RF4, RF5      	|
| RF10          	| O sistema deve permitir o cadastro de SCO                   	|               	|
| RF11          	| O sistema deve controlar a manutenção de viaturas           	| RF9           	|
| RF11          	| O sistema deve controlar a manutenção de equipamentos       	| RF7           	|
| RF12          	| O sistema deve controlar a kilometragem das viaturas        	| RF1, RF9      	|
| RF13          	| O sistema deve controlar os cursos de uma Pessoa            	| RF1, RF8      	|
| RF14          	| O sistema deve controlar o empenho de Recursos Operacionais 	| RF5           	|

#### 1.4.2 Requisitos Não Funcionais

| Identificador 	| Descrição                                          	| Depende 	|
|---------------	|----------------------------------------------------	|---------	|
| RNF1          	| Serviços Web hospedados em servidor                	|         	|
| RNF2          	| Banco de dados persistente para armazenar os dados 	| RNF1    	|
| RNF3          	| Integridade e segurança nos dados armazenados      	| RNF2    	|


#### 1.4.3 Regras de Negócio

| Identificador 	| Descrição                                                                                                                                                                                               	| Depende          	|
|---------------	|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|------------------	|
| RNF1          	| As Pessoas possuem dados pessoais, como Matricula e telefones                                                                                                                                           	|                  	|
| RNF2          	| Um Militar possui Posto\Graduação e seus cursos                                                                                                                                                         	| RNF1             	|
| RNF3          	| As associações possuem dados como código da associação, data de fundação, sigla, nome completo, nome do presidente, e-mail e telefone.                                                                  	|                  	|
| RNF4          	| Um Civil possui origem e função                                                                                                                                                                         	| RN1              	|
| RNF5          	| Um Recurso Operacional possui equipes, equipamentos, viaturas, data e hora de inicio, data e hora de fim e seus empenhos.                                                                               	|                  	|
| RNF6          	| Uma unidade possui seu nome, comandante, subcomante, recursos operacionais, equipamentos, pessoas e viaturas.                                                                                           	| RN1              	|
| RNF7          	| Para progredir de Kyu ou Dan o atleta deve estar na graduação imediatamente anterior e ser aprovado em exame de faixa.                                                                                  	| RDN3             	|
| RNF8          	| Uma competição é composta por um ou mais eventos                                                                                                                                                        	|                  	|
| RNF9          	| Uma copa ou torneio não é composta de etapas                                                                                                                                                            	|                  	|
| RNF10         	| Em caso de troca de associação o atleta solicita a FEK que realiza e mantém o histórico deste atleta                                                                                                    	| RDN1, RDN2, RDN4 	|
| RNF11         	| Um Campeonato, Copa ou Torneio possui três tipos de modalidades Kata (Demonstração individual), Kata Equipe (Demonstração coletiva) e Kumitê (confronto entre dois atletas).                            	|                  	|
| RNF12         	| Os atletas são divididos em categorias de acordo com o Tipo de modalidade, Idade, Graduação e Peso.                                                                                                     	| RDN9             	|
| RNF13         	| As categorias são definidas no início de cada ano e perduram por todo o Competição.                                                                                                                     	|                  	|
| RNF14         	| As Copas ou torneios podem possuir divisão de categorias específica.                                                                                                                                    	| RDN9             	|
| RNF15         	| Um atleta pode realizar a inscrição em Evento de Competição em uma categoria individual de Kata, uma categoria de Kata Equipe e uma categoria de Kumitê respeitando sempre sua idade, graduação e peso. 	|                  	|



## 2 - PROJETO DETALHADO

### 2.1	- Diagramas para exemplificar a Solução

![N|Solid](https://uploaddeimagens.com.br/images/000/715/794/original/2.png?1473554756)
##### Figura 2: Diagrama de Classes UML

![N|Solid](https://uploaddeimagens.com.br/images/000/715/806/original/3.png?1473555763)
##### Figura 3: Modelo do Entidade Relacionamento

![N|Solid](https://uploaddeimagens.com.br/images/000/715/800/original/4.png?1473555181)
##### Figura 4: Diagrama de Implantação

### 2.2	- Definição da Arquitetura de Software

A arquitetura de software do sistema baseia-se em uma combinação dos estilos de Modelo de domínio e Padrão Camada de Serviço com a intenção de tornar a aplicação mais organizada e fácil manutenção. Inicialmente, três partições principais foram definidas para o sistema, procurando-se preservar a divisão em camadas do padrão MVC. Cada uma dessas camadas, por sua vez, estão dispostas da seguinte forma: Camada de Interface com Usuário (View), Camada de Lógica de Negócio (Control) e Camada de Persistência (Model). A Figura 3 mostra a arquitetura proposta.

O projeto deve ser fortemente orientado a baixo acoplamento e alta coesão, primando pela melhor separação de responsabilidades. Todo o projeto deverá ser feito utilizando um arquitetura separada em camadas conforme apresentado como requisito não funcional, onde cada camada conterá apenas os algorítimos relacionados à sua responsabilidade.

A camada de View (Interface) deve conter apenas as lógicas de telas, validações de campos, acionamentos de comandos, códigos para design de interface etc. A camada de Controle deve conter as lógicas de autenticação, auditoria, manutenção de usuários, logicas não relacionadas a interfaces gráficas, regras de negócio, dados (comandos sql ou para utilização de mecanismos de persistência ORM) e segurança. A camada de modelo conterá os objetos mapeados para a implementação contendo seus atributos e métodos para interação dos objetos.

![N|Solid](https://uploaddeimagens.com.br/images/000/715/803/original/5.png?1473555302)
##### Figura 5: Arquitetura de Software

### 2.3	- Descrição da Tecnologia Utilizada

Nesta seção descrevemos objetivamente as tecnologias utilizadas na primeira parte do desenvolvimento do projeto.

O sistema em questão trata-se de um Sistema de Informação e levando em consideração suas características, optamos por escolher as seguintes tecnologias:

#### Tecnologias

| Ferramenta | Tipo                      |
|------------|---------------------------|
| Java       | Linguagem de Programação  |
| PostgreSQL | Banco de Dados Relacional |
| JPA        | Framework ORM             |
| VRaptor    | Framework UI              |

#### 2.3.1 - JAVA

Como o sistema não será nosso, mas sim da Corpo de Bombeiros Militar do Espírito Santo - CBMES, optamos por utilizar uma linguagem já utilizada dentro da corporação, para assim facilitar manutenção que será aplicada pelos mesmos. 

#### 2.3.2 - PostgreSQL

Optamos pelo PostgreSQL pelo mesmo motivo que optamos pelo JAVA, facilitar a manutenção por parte da CBMES. Alem de se um banco bem robusto e ser opensource.

#### 2.3.3 JPA

JPA é uma especificação de Persistência da plataforma Java, para persistir as classes java em bancos de dados relacionais.
Java Persistenci API. Isso facilitará a utilização do banco em Java.

#### 2.3.4 - VRaptor

Como JAVA é mais complicado para se desenvolver, do que outras linguagens, optamos por utilizar o VRaptor, iniciativa brasileira para Controller MVC, é utilizado para facilitar o desenvolvimento web, evitando o contato com as classes pouco amigáveis do javax.servlet, deixando o código legível e desacoplado, ideal para testes. Com isso esperamos agilizar e facilitar o desenvolvimento do sistema na linguagem JAVA.

### 2.4	- Telas do Sistema

#### 2.4.1 - Tela de Login

![N|Solid](https://uploaddeimagens.com.br/images/000/715/813/original/1_Login.png?1473556130)

O acesso ao sistema será liberado somente para pessoas autorizadas, nessa tela o usuário poderá entrar com seu login e senha para ter acesso ao sistema.

#### 2.4.2 - Tela Cadastro Unidade

![N|Solid](https://uploaddeimagens.com.br/images/000/715/819/original/2_Cadastrar_Unidade.png?1473556461)

Nessa tela será realizado o cadastro de uma unidade, o usuário entrará com os dados da unidade e em seguida terá que adicionar um Comandante e Subcomandante, que serão os responsáveis pela Unidade, ao se clicar no botão de adicionar no Comandante ou Subcomandante a tela Adicionar Responsáveis será exibida para a seleção dos mesmos.

#### 2.4.3 - Tela Adicionar Responsáveis

![N|Solid](https://uploaddeimagens.com.br/images/000/715/820/original/3_Adicionar_Comandante_e_SubComandante.png?1473556482)

Nessa tela será possível a seleção de um Comandante e Subcomandante que serão responsáveis pela Unidade. O usuário poderá filtrar a lista pelo posto, na lista poderá selecionar a linha desejada e ao clicar em salvar a opção escolhida será salva.

#### 2.4.4 - Tela Cadastro Militar

![N|Solid](https://uploaddeimagens.com.br/images/000/715/823/original/4_Cadastro_Bombeiro.png?1473556614)

Nessa tela será realizado o cadastro dos militares de uma Unidade, o usuário entrará com os dados pessoais e endereço do militar, ao clicar em salvar o militar será cadastrado na Unidade.

#### 2.4.5 - Tela Cadastro Materiais

![N|Solid](https://uploaddeimagens.com.br/images/000/715/824/original/5_Cadastro_Materiais.png?1473556657)

Nessa tela será possível cadastrar os materiais que ficarão no almoxarifado de uma Unidade, o usuário entrará com os dados do equipamento e ao clicar em salvar ele será cadastrado no sistema.

#### 2.4.6 - Tela Cadastro Viaturas

![N|Solid](https://uploaddeimagens.com.br/images/000/715/828/original/6_Cadastro_Viaturas.png?1473556781)

Nessa tela será realizado o cadastro das viaturas de uma Unidade, o usuário entrara com os dados do veículo e ao clicar em salvar o veículo será cadastrado.

#### 2.4.7 - Tela Criar SCO

![N|Solid](https://uploaddeimagens.com.br/images/000/715/829/original/7_Montar_SCO.png?1473556806)

Nessa tela será realizada a criação de um SCO, o usuário entrará com os dados do SCO e logo em seguida deverá adicionar os recursos na tela AdicionarRecursosSCO, os recursos adicionados serão listados na tabela contendo em cada linha a Unidade e os recursos alocados da mesma, ao clicar em salvar o SCO será criado.

#### 2.4.8 - Tela AdicionarRecursosSCO

![N|Solid](https://uploaddeimagens.com.br/images/000/715/830/original/8_Adicionar_Recursos.png?1473556827)

Nessa tela o usuário fará a alocação dos recursos das Unidades para a criação do SCO, nessa lista serão exibidos os recursos disponíveis nas Unidades, ele terá a opção de filtrar por Unidade e por Tipo de Recurso (Viatura, Bombeiro, Equipamentos), para se alocar um recurso o usuário deve selecionar a linha desejada e ao clicar em adicionar o recurso será adicionado na lista de recursos alocados na criação do SCO.



## 3 - GESTÃO DE CONFIGURAÇÃO

### 3.1 - Metodologia

#### 3.1.1 - Política de branches

Há o branch principal (master) que detém a estória oficial do projeto. Quando uma nova funcionalidade for iniciada, uma nova branch deve ser criada na ponta de master.

Assim, as pessoas que vão trabalhar nessa funcionalidade, poderão trabalhar independentemente dos outros, e sem se preocupar em atrapalhar o funcionamento do projeto principal.

Essa dinâmica pode ser utilizada junto com a dinâmica de Pull Request para que haja maior controle do repositório. O Pull Request é um workflow que existe para ser combinado com outras políticas. Ele apenas especifica que novas contribuições podem (ou talvez devam) ser integradas ao projeto usando pull requests.

Ao terminar ama funcionalidade, é feito um pull request solicitando que as mudanças sejam revistas e então integradas ao projeto oficial quando forem aceitas.

As pull request também são um ótimo meio de discutir sobre o código, já que referenciam mudanças específicas no projeto. A equipe pode então discutir a contribuição de João e, se necessário, fazer mudanças ao código. E somente quando tudo estiver correto, a pull request será aceita, sendo feito, então, um merge da branch a branch master.

#### 3.1.2 - Padrão de nomenclatura
Os commits devem possuir suas mensagens escritas em português e seguir o padrão: ao fazer um commit, dê detalhes do que foi alterado. Crie uma breve descrição, iniciando com uma ação no passado e em maiúsculo:
* ADICIONADO
* CORRIGIDO
* ALTERADO
* ATUALIZADO

#### Tente ser descritivo:
* CORRIGIDO bug de SQL da ação de suspender cliente de biblioteca
* CORRIGIDO bug durante o login que dava erro de SQL quando mais de um IP era fornecido pelo cliente

#### Evite descrições como:
* Corrigido bug
* Função do programa feita

### 3.2 - Arquitetura

#### Ferramentas utilizadas
* GitHub
* Travis
* Slack

#### GitHub

Será utilizado o GitHub como ferramenta de apoio para a gerência de configuração do projeto, como controle de armazenamento e de versão.

GitHub é um sistema de controle de versão de arquivos. Através deles podemos desenvolver projetos na qual diversas pessoas podem contribuir simultaneamente no mesmo, editando e criando novos arquivos e permitindo que os mesmos possam existir sem o risco de suas alterações serem sobrescritas.

#### Travis CI

O GitHub será atrelado ao Travis. O Travis CI é um serviço de Integração Contínua na nuvem que pode ser conectado a repositórios no GitHub. Ele é gratuito para repositórios públicos e pago para repositórios privados.

A característica mais importante do CI está seu reporting. O fato de que é possível ver se um commit foi feito, teste estão falharam, quem fez o quê, quando e como, tudo isso é notificado por e-mail, essas coisas fazem do Travis uma ferramenta valiosa no conjunto de ferramentas de um projeto.

Toda vez que dermos um push no nosso repositório do GitHub, o Travis irá executar os seguintes passos:
* Criar uma máquina virtual em branco
* Pegar o código-fonte no GitHub
* Fazer o deploy da aplicação
* Rodar os testes
* Notificar o usuário (via e-mail, por exemplo, mas no nosso caso será via Slack)

#### Slack

Slack é um software de comunicação de equipes com suporte a canais, conversas privadas, integração com serviços externos.

O Slack conta com milhares de integrações de outros serviços, como o popular Trello. Você é notificado, por exemplo, sobre cards que mencionam seu nome ou prazos finais de tarefas que estão se aproximando, tudo isso diretamente no ambiente de discussão da sua equipe. Dito isso usaremos isso mas integrado com o Travis, ou seja, aquela função do Travis de notificação por e-mail que foi citada acima agora essas notificações serão redirecionadas para o grupo do projeto no Slack, também deixando nossos e-mail mais limpos.