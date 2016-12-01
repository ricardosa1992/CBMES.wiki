# DIAGRAMAS PARA EXEMPLIFICAR A SOLUÇÃO

#### Diagrama de Classes UML
![](https://s22.postimg.org/i5au5swr3/Diagrama_de_Classe.jpg)

# DEFINIÇÃO DA ARQUITETURA DE SOFTWARE
A arquitetura de software do sistema baseia-se em uma combinação dos estilos de Modelo de domínio e Padrão Camada de Serviço com a intenção de tornar a aplicação mais organizada e fácil manutenção. Inicialmente, três partições principais foram definidas para o sistema, procurando-se preservar a divisão em camadas do padrão MVC. Cada uma dessas camadas, por sua vez, está disposta da seguinte forma: Camada de Interface com Usuário (View), Camada de Lógica de Negócio (Control) e Camada de Persistência (Model). A Figura 3 mostra a arquitetura proposta.

O projeto deve ser fortemente orientado a baixo acoplamento e alta coesão, primando pela melhor separação de responsabilidades. Todo o projeto deverá ser feito utilizando uma arquitetura separada em camadas conforme apresentado como requisito não funcional, onde cada camada conterá apenas os algoritmos relacionados à sua responsabilidade.

A camada de View (Interface) deve conter apenas as lógicas de telas, validações de campos, acionamentos de comandos, códigos para design de interface etc. A camada de Controle deve conter as lógicas de autenticação, auditoria, manutenção de usuários, lógicas não relacionadas a interfaces gráficas, regras de negócio, dados (comandos SQL ou para utilização de mecanismos de persistência ORM) e segurança. A camada de modelo conterá os objetos mapeados para a implementação contendo seus atributos e métodos para interação dos objetos.

#### Diagrama de Arquitetura
![]()




# DESCRIÇÃO DA TECNOLOGIA UTILIZADA

Nesta seção descrevemos objetivamente as tecnologias utilizadas na primeira parte do desenvolvimento do projeto.

O sistema em questão trata-se de um Sistema de Informação e levando em consideração suas características, optamos por escolher as seguintes tecnologias:

#### Tecnologias
| Ferramenta | Tipo                                       |
|------------|--------------------------------------------|
| Java       | Linguagem,de Programação                   |
| PostgreSQL | Banco,de Dados Relacional                  |
| JPA        | API,de Persistência                        |
| JDBC       | API,de Persistência                        |
| Hibernate  | Frameworks de Mapeamento objeto/relacional |
| Driver     | Driver API-Nativo                          |
| Java,Swing | API,de Interface Gráfica                   |

#### JAVA
Como o sistema não será nosso, mas sim do Corpo de Bombeiros Militar do Espírito Santo - CBMES, optamos por utilizar uma linguagem já utilizada dentro da corporação, para assim facilitar manutenção que será aplicada pelos mesmos.

#### PostgreSQL
Optamos pelo PostgreSQL pelo mesmo motivo que optamos pelo JAVA, facilitar a manutenção por parte da CBMES. Além de ser um banco bem robusto e ser open source.

#### JPA
JPA é uma especificação de Persistência da plataforma Java, para persistir as classes java em bancos de dados relacionais. Java Persistence API. Usaremos ela para facilitar a utilização do banco em Java.

#### JDBC
JDBC é um conjunto de classes e interfaces (API) escritas em Java que fazem o envio de instruções SQL para qualquer banco de dados relacional. O JDBC será usado por nós por ser uma API de baixo nível e servir de base para a API JPA de mais alto nível.

#### Hibernate
Hibernate é um framework de mapeamento objeto/relacional que implementa as funcionalidades da JPA. Usaremos esse framework para simplificar o desenvolvimento.

#### Driver
O driver API-Nativo traduz as chamadas JDBC para as chamadas da API cliente do banco de dados usado. Como a Ponte JDBC-ODBC. Será usado por nós para para conectar e interagir com a base de dados (sdro) desenvolvida por nós.

#### Java Swing
O Swing é um framework que disponibiliza um conjunto de elementos gráficos para ser utilizado na plataforma Java.


# TELAS DO SISTEMA

#### Tela Login
O acesso ao sistema será liberado somente para pessoas autorizadas, nesta tela o usuário poderá entrar com seu login e senha para ter acesso ao sistema.
![](https://s9.postimg.org/elu3bt9hb/1_Tela_Login.png)

#### Tela Principal
Tela que é mostrada logo após fazer um login, a partir dela é possível acessar todas a outras funções acessado a barra de menus na parte superior da tela.
![](https://s9.postimg.org/r1qt5k2tb/2_Tela_Inicial.png)

#### Tela Lista de Unidades
Tela onde é listada todas as Unidade, ao clicar em uma das unidades você é redirecionado para a tela de Cadastrar/Alterar/Excluir Unidades.
![](https://s9.postimg.org/6vnb6o75r/3_Tela_Lista_de_Unidades.png)

#### Tela Cadastrar/Alterar/Excluir Unidade
Nessa tela será realizado o cadastro de uma unidade, o usuário entrará com os dados da unidade e em seguida terá que adicionar um Comandante e Subcomandante, que serão os responsáveis pela Unidade. Nesta tela também é feita a alteração dos dados da Unidades.
![](https://s9.postimg.org/nkor2l3r3/4_Tela_Cadastrar_Unidades.png)

#### Tela Cadastro Viatura
Nessa tela será realizado o cadastro das viaturas de uma Unidade, o usuário entrará com os dados do veículo e ao clicar em salvar o veículo será cadastrado.
![](https://s9.postimg.org/e1f294g8v/5_Tela_Cadastro_Viatura.png)

#### Tela Editar Viaturas
Nesta tela será possível visualizar uma listagem de Viaturas, e ao clicar em uma das Viaturas os dados aparecerão abaixo, e assim sendo possível editar esses dados e salvá-los.
![](https://s9.postimg.org/k3mozm4ov/6_Tela_Editar_Viaturas.png)

#### Tela Cadastro Equipamento
Nessa tela será possível cadastrar os materiais de uma Unidade, o usuário entrará com os dados do equipamento e ao clicar em salvar ele será cadastrado no sistema.
![](https://s9.postimg.org/e3yxvyjwf/7_Tela_Cadastro_Equipamento.png)

#### Tela Editar Equipamento
Tela onde será feita a edição de equipamentos. Na barra “Pesquisar” será digitado o nome do equipamento, na listagem abaixo ele será selecionado e assim podendo editá-lo ou excluí-lo.
![](https://s9.postimg.org/xac4z50e7/8_Tela_Editar_Equipamento.png)

#### Tela Cadastro SCO
Nessa tela será realizada a criação de um SCO, o usuário entrará com os dados do SCO e logo em seguida deverá adicionar os empenhos do SCO.
![](https://s18.postimg.org/au5wsddmh/SCO.png)

#### Tela Cadastro SCO (Empenho)
Nessa tela será realizada a criação de um empenho para o SCO, o usuário entrará com os dados do empenho e logo em seguida deverá adicionar a equipe responsável por aquele empenho.
![](https://s22.postimg.org/f7bc7nuhd/Empenho.png)

#### Tela Cadastro SCO (Equipe)
Nessa tela será realizada a locação de uma equipe responsável pelo empenho do SCO, o usuário selecionará a equipe e logo em seguida deverá adicionar os recursos na área “Adicionar recursos”.
![](https://s12.postimg.org/wy0germgt/Equipe.png)

#### Tela Cadastro Equipe
Nessa tela será realizado o cadastro e alterações das Equipes, o usuário entrará com os dados e ao clicar em salvar a Equipa será cadastrada.
![](https://s3.postimg.org/j24mt8277/tela_Equipe.png)

#### Tela Alocação de Recursos (Equipamento e Viatura)
Tela onde é feita a alocação das viaturas, partindo da lista de viaturas, e os equipamentos disponíveis para determinada viatura.
![](https://s9.postimg.org/hhbrwf2v3/12_Tela_Aloca_o_de_Recursos.png)

#### Tela Alocação de Recursos (Militares)
Tela onde é feita a alocação das militares, partindo da lista de militares, podendo alocar ou liberar um Militar.
![](https://s12.postimg.org/alotmq7jh/alocar_Militares.png)

#### Tela Alocação de Recursos (Liberar Viaturas)
Tela onde é feita a desalocação das viaturas, partindo da lista de viaturas, e os equipamentos disponíveis para determinada viatura.
![](https://s12.postimg.org/syyqzrrn1/libera_Viaturas.png)


# DESCRIÇÃO DOS PADRÕES DE PROJETO UTILIZADOS

### MVC
No MVC é buscado a organização do projeto de uma maneira que facilite a reusabilidade e manutenção.

Na camada de Model, ficam as classes que fazem a comunicação com o Banco de Dados, representando estas informações. A camada de Controller é responsável por gerenciar eventos e acionar as classes de modelo para realizar alterações nas informações. A camada View então vai exibir os novos dados do Model ao usuário.

O fluxo MVC vária de acordo com a implementação, no entanto geralmente ele segue o esquema:
* 1 - O usuário interage com a interface
* 2 - O controlador gerencia os eventos da interface, invocando uma ação apropriada
* 3 - O modelo é notificado da ação, alterando o estado do modelo
* 4 - A visão é notificada da alteração e é atualizada

Apesar do fluxo ser bem parecido com o do padrão Observer, as implementações do padrão MVC oferecem uma série de recursos a mais, tornando o MVC mais geral.

Classes utilizadoras: O projeto em si.

Justificativa de uso: Ao utilizar o padrão, alterações ficam contidas nas suas camadas, ou afetam o mínimo possível outras camadas. Com isso a manutenção se torna mais pratica e mais fácil, aumentando os níveis de manutenibilidade do sistema.


### DAO - Data Access Object
Segundo um artigo publicado pela Oracle em 2002, o DAO gerencia a conexão com a fonte de dados para obter e armazenar dados. O DAO implementa o mecanismo de acesso necessário para trabalhar com a fonte de dados. A fonte de dados pode ser um armazenamento persistente, um serviço externo, um repositório, ou um serviço de negócios. O componente de negócios que depende do DAO usa a interface mais simples exposta pelo DAO. O DAO oculta completamente os detalhes de implementação da fontes de dados. Isso permite que o DAO se adapte a diferentes esquemas de armazenamento sem afetar seus clientes ou componentes de negócios. Essencialmente, a DAO atua como um adaptador entre o componente e a fonte de dados.

Classes utilizadoras: AbstractDAO, CategoriaDAO, EmpenhoDAO, EquipamentoDAO, EquipeDAO, MilitarDAO, SafoFuncionarioDAO, SafoPostoGraduacaoDAO, ScoDAO, StatusDAO, TipocombustivelDAO, TipoviaturaDAO, UnidadesDAO, UsuarioDAO, ViaturaDAO.

Justificativa de uso: O padrão DAO foi utilizado nessas classes para implementar métodos para persistência e manipulação de dados. Esses métodos podem ser os CRUDs básicos e também métodos que buscam listas do banco com diversos tipos de filtros. Todas as classesDAO estendem a AbstractDAO e utilizam métodos compartilhados. Assim podemos abstrair melhor as funções relacionadas a interação com o banco de dados na hora de implementar as classes ligadas a camada de lógica de negócio do trabalho.


### Singleton
Segundo GAMMA (1998), o objetivo do Singleton "Garantir que uma classe tenha somente uma instância e fornece um ponto global de acesso para a mesma". Com o uso do padrão garantimos que só teremos uma instância de uma determinada classe.

Classes utilizadoras: Sessao, TelaAlocacao.

Justificativa de uso: O sistema possui um controle de acesso as funcionalidades, a classe Sessao guarda informações sobre o usuário logado para que se libere as funcionalidades diponíveis para ele, o padrão singleton vai garantir que só exista uma instância dessa classe, assim não haverá possibilidade de criação de novas Sessões para o mesmo usuário. A TelaAlocacao interage com a TelaAlocacaoEquipamento durante o processo de alocação de um equipamento em uma viatura, para que a TelaAlocacaoEquipamento retorne os dados solicitados pela TelaAlocacao foi necessário o uso do padrão Singleton, assim a TelaAlocacaoEquipamento terá uma instância da TelaAlocacao como atributo. 


### Adapter
“Converter a interface de uma classe em outra interface, esperada pelo cliente. O Adapter permite que interfaces incompatíveis trabalhem em conjunto – o que, de outra forma, seria impossível.” [1]

Resumindo, dado um conjunto de classes com mesma responsabilidade, mas interfaces diferentes, é usado o Adapter para unificar o acesso a qualquer uma delas.

Classes utilizadoras: ControlMilitarAdapter, MilitarAdapter

Justificativa de uso: Dos dados existentes em nosso projeto, os dados ferentes a Militares são dados externos, foram fornecidos pelo CBMES. Por tanto foi necessário um tratamento nos dados utilizando o padrão adapter.


# REFERÊNCIAS

#### DUARTE. Core J2EE Patterns - Data Access Object. Disponível em <http://www.oracle.com/technetwork/java/dataaccessobject-138824.html>. Acesso em: 25 out 2016.

#### DUARTE. Metodologia Rails: Análise Da Arquitetura Model View Controller Aplicada. Disponível em <http://www.bibliotecadigital.ufmg.br/dspace/bitstream/handle/1843/BUOS-94MMY9/andreyrochaduarte.pdf?sequence=1>. Acesso em: 25 out 2016.

#### GAMMA, Erich et al. Design Paterns: Elements of Reusable Object-Oriented Software. Reading: Addison-Wesley, 1998.

#### SOMMERVILLE, Ian. Engenharia de Software. 6 ed. São Paulo: Addison Wesley, 2006.

#### RUBY, Sam; THOMAS, Dave; HANSSON, David. Agile Web Development With Rails. 3 ed. Raleigh: The Pragmatic Bookshelf, 2009.