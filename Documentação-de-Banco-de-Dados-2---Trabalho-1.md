# 1 - COMPONENTES
Ricardo Sabaini e Tiago Assunção




# 2 - INTRODUÇÃO E MOTIVAÇÃO
O Corpo de Bombeiros Militar do Espírito Santo buscando melhoria no controle de disponibilidade de Recursos Operacionais em tempo real, busca o desenvolvimento de um sistema para executar tarefas relativas ao gerenciamento de viaturas, pessoas e equipamentos. Este documento irá apresentar a documentação do sistema para a implementação de um controle de Disponibilidade de pessoas, equipamentos e viaturas visando o controle em tempo real de utilização destes. O sistema tem por propósito disponibilizar em tempo real a situação de efetivo materiais e viaturas para subsidiar a tomada de decisões em casos de eventos de grande vulto (grandes incêndios, desabamentos, fortes chuvas, enchentes etc) na formação do Sistema de Comando de Incidentes (SCO) - estrutura não convencional durante o atendimento rotineiro - baseado nas informações que são atualizadas diariamente pelas equipes ao assumirem o serviço, pelos almoxarifes das unidades e pela diretoria de operações. Após implementado o sistema permitira uma resposta mais rápida aos eventos, através da composição e gerenciamento dos recursos operacionais otimizados pelo sistema e em tempo real.




# 3 - MINI-MUNDO
O Corpo de Bombeiros Militar do Espírito Santo – CBMES, em eventos de grandes proporções como por exemplo, grandes incêndios, desabamentos, fortes chuvas, enchentes, entre outros, possui a necessidade de realocar recursos (viaturas, bombeiros, equipamentos diversos) de outros Quartéis/Unidades e concentrá-los no atendimento e resolução da situação de maneira efetiva.

Com isso existe a necessidade de saber, quais recursos cada Unidade possui e quais estão disponíveis, pois existe a possibilidade de que de 10 viaturas de uma Unidade 4 estejam em manutenção, e assim a Diretoria de Operações realocar esses recursos ao Sistema de Comando de Incidentes - SCO. O SCO é uma Unidade temporária criada quando eventos de grandes proporções ocorrem, sendo ela a responsável por gerenciar os recursos de outras unidades e assim atender ao evento em questão e a Diretoria de Operações é a responsável por alocar recursos, dar início e fim aos SCO.

Atualmente essa tarefa de realocação é feita de maneira manual, utilizando planilhas de Excel. CBMES buscando melhoria no controle de disponibilidade de Recursos Operacionais em tempo real, busca o desenvolvimento de um sistema para executar tarefas relativas ao gerenciamento de recursos.

O sistema tem por propósito disponibilizar em tempo real a situação dos recursos para subsidiar a tomada de decisões em casos de eventos de grandes proporções. Após implementado o sistema permitirá uma resposta mais rápida aos eventos, através da composição e gerenciamento dos recursos operacionais otimizados pelo sistema e em tempo real, assim melhorando de forma visível a qualidade do atendimento à população por parte do CBMES.




# 4 - RASCUNHOS BÁSICOS DA INTERFACE (MOCKUPS)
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




# 5 - MODELO CONCEITUAL

## 5.1 - NOTACAO ENTIDADE RELACIONAMENTO
![](https://s11.postimg.org/qnoqpcje9/image.jpg)

## 5.2 - NOTAÇÃO UML
![](https://s11.postimg.org/wkhvcipn7/Diagrama_de_Classe.jpg)

## 5.3 - DECISÕES DE PROJETO

* Campo isCBMES: em nosso projeto optamos por um campo boolean na tabela Viatura, pois no corpo de bombeiros em casos de urgência existem viaturas que podem ser mandadas de outras partições do governos, por exemplo um ambulância do SUS. Por isso a necessidade de identificar se viatura X pertence ao corpo de bombeiros. <br>

## 5.4 DESCRIÇÃO DOS DADOS

> EMPENHO: Tabela que armazena as informações relativas ao um empenho <br>
> * descricao: descrição do registro do uso de equipes de um SCO <br>
> * dataInicio: data de início do empenho. <br>
> * dataFim: data de fim do empenho. <br><br>

> EQUIPE: Tabela que armazena as informações relativas a uma equipe <br>
> * descricao: conjunto de militares que atenderá um SCO <br><br>

> MILITAR: Tabela que armazena as informações relativas a um militar <br>
> * isAlocado: valor booleano que indica se o militar está ou não disponível. <br><br>

> SAFO_funcionario: Tabela que armazena as informações relativas a um funcionário <br>
> * data_ult_alteracao: data da última vez que foi feita a consulta ao banco externo <br>
> * usuario_ult_alteraca: ultimo usuário a acessar o sistema e modifica-lo <br>
> * versao: versão da alteração <br><br>

> SCO:  <br>
> * nome: nome do SCO <br>
> * dataInico: data de início <br>
> * dataFim: data de fim <br>
> * local: local do evento do SCO <br><br>

> VIATURA: <br>
> * isAlocado: valor booleano que informa se uma viatura está ou não alocada <br>
> * isCBMES: informa se um viatura é ou não do CBMES <br>
> * prefixo: códigos que identificam as viaturas <br>
> * placa: valor que identifica a placa do veículo <br>
> * marca: marca do veículo <br>
> * modelo: modelo do veículo <br>
> * ano: ano de fabricação do carro <br>
> * capAgua: capacidade de água de um carro <br>
> * capPessoas: capacidade de pessoas do carro <br><br>

> TIPOCOMBUSTIVEL: <br>
> * descricao: descrição do tipo do combustível <br><br>

> CATEGORIA: <br>
> * descricao: descrição da categoria <br><br>

> TIPOVIATURA: <br>
> * descricao: descrição do tipo da viatura <br><br>

> STATUS: <br>
> * descricao: descrição do status <br><br>

> UNIDADE: <br>
> * nome: nome da unidade <br><br>

> EQUIPAMENTE: <br>
> * nome: nome do equipamento <br>
> * marca: marca do equipamento <br>
> * isAlocado: valor que informa se o equipamento está ou não alocado <br><br>




# 6 - MODELO LÓGICO
![](https://s17.postimg.org/5rbt67pmn/Sem_t_tulo.png)




# 7 - MODELO FÍSICO
Link para os codigos SQL: https://github.com/ricardosa1992/CBMES/tree/tiagoassun/bd_sdro




# 8 - INSERT APLICADO NAS TABELAS DO BANCO DE DADOS

## 8.1 - DETALHAMENTO DAS INFORMAÇÕES
>    a) Todos os dados foram fornecidos pelo Corpo de Bombeiros Militar do Espírito Santo. Processo de obtenção coloca reuniões com stakeholder. Parte dos dados foram coletadas de uma planilha do Excel ja existente. <br>
>    b) Todos os códigos reutilizados, foram fornecidos pelo Corpo de Bombeiros Militar do Espírito Santo - CBMES. Que no caso foram algumas tabelas que já constam no Banco de Dados do CBMES, e parte de um sistema já existente. <br>
>    c) Um de nosso membros trabalha no CBMES, por isso todas e informações obtidas foram por meio do mesmo. Foram feitas um total de 3 reuniões, e alongo delas nos foi passado as informações necessárias. <br>

## 8.2 INCLUSÃO DO SCRIPT PARA CRIAÇÃO DE TABELA E INSERÇÃO DOS DADOS
Link para os codigos SQL: https://github.com/ricardosa1992/CBMES/tree/tiagoassun/bd_sdro

> a) Se você estiver no Linux executar o arquivo denominado "exec_cria_tabelas_insere_dadosN.sh" para criar as tabelas e inserções. Se você estiver no Windows executar o arquivo denominado "exec_cria_tabelas_insere_dados.bat" para criar as tabelas e inserções. <br>
> b) O script por padrão está adicionando os um milhão e meio de registros. <br>
> c) ATENÇÃO!!! Se for utilizar as funções de inserção de um milhão e meio de registros, favor não executar o arquivo "8_insert_viatura". Para isso abra o "aquivo.sh" ou o "arquivo.bat" e comente onde o script escuta o "8_insert_viatura". <br>




# 9 - TABELAS E PRINCIPAIS CONSULTAS

## 9.1 - GERACAO DE DADOS (MÍNIMO DE 1,5 MILHÃO DE REGISTROS PARA PRINCIPAL RELAÇAO)
```sql
CREATE OR REPLACE FUNCTION random_string(INTEGER)
RETURNS text AS
$BODY$
SELECT array_to_string(
    ARRAY (
        SELECT substring(
            'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz'
            FROM (ceil(random()*62))::int FOR 1
        )
        FROM generate_series(1, $1)
    ), 
    ''
)
$BODY$
LANGUAGE sql VOLATILE;


################################################################################################


CREATE or replace FUNCTION insert_viatura() 
RETURNS void AS $$
BEGIN
	FOR i IN 1..1300000 LOOP
		INSERT INTO public.viatura(isalocado, iscbmes, prefixo, placa, marca, modelo, ano, capagua, cappessoas, idcategoria, idtipoviatura, idstatus, idtipocombustivel, idunidade, idequipe, idsco)
		VALUES (false, false, random_string(4), random_string(5), random_string(10), random_string(10), 1+ round(random() * 2000), 1+ round(random() * 10),1+ round(random() * 8) , 1+ round(random() * 4),1+ round(random() * 19), 1+ round(random() * 3), 1+ round(random() * 7),1+ round(random() * 18), 1+ round(random() * 99), 1+ round(random() * 99));
	END LOOP;
END;
$$ LANGUAGE 'plpgsql';

------------------------------------------------------------------------------------------------

select insert_viatura();


################################################################################################


CREATE or replace FUNCTION insert_equipamento() 
RETURNS void AS $$
BEGIN
	FOR i IN 1..1500000 LOOP
		INSERT INTO public.equipamento(nome, marca, isalocado, idstatus, idunidade, idviatura)
		VALUES (random_string(10),random_string(10),false, 1+ round(random() * 3), 1+ round(random() * 18),1 + round(random() * 90000));
	END LOOP;
END;
$$ LANGUAGE 'plpgsql';

------------------------------------------------------------------------------------------------

select insert_equipamento();
```


## 9.2 SELECT DAS TABELAS COM PRIMEIROS 10 REGISTROS INSERIDOS
#### Obs: algumas das tabelas não possuem mais de 10 registros.

#### Tabela Categoria
```sql
SELECT * FROM categoria LIMIT 10;
```
![](https://s17.postimg.org/t5crh3brj/image.jpg)

#### Tabela Equipamento
```sql
SELECT * FROM equipamento LIMIT 10;
```
![](https://s14.postimg.org/nw2mf44rl/image.jpg)

#### Tabela Equipe
```sql
SELECT * FROM equipe LIMIT 10;
```
![](https://s12.postimg.org/yoxyecsct/image.jpg)

#### Tabela Militar
```sql
SELECT * FROM militar LIMIT 10;
```
![](https://s14.postimg.org/3s2qtoeu9/image.jpg)

#### Tabela Safo_Funcionario
```sql
SELECT * FROM safo_funcionario LIMIT 10;
```
![](https://s11.postimg.org/pp4vxz06b/image.jpg)

#### Tabela Safo_lotacao
```sql
SELECT * FROM safo_lotacao LIMIT 10;
```
![](https://s18.postimg.org/iixnjlfx5/image.jpg)

#### Tabela Safo Posto Graduação
```sql
SELECT * FROM safo_posto_graducao LIMIT 10;
```
![](https://s13.postimg.org/9o42qfplj/image.jpg)

#### Tabela SCO
```sql
SELECT * FROM sco LIMIT 10;
```
![](https://s18.postimg.org/vgn1huni1/image.jpg)

#### Tabela Status
```sql
SELECT * FROM status LIMIT 10;
```
![](https://s13.postimg.org/opzb47q9j/image.jpg)

#### Tabela Tipo Combustível
```sql
SELECT * FROM tipocombustivel LIMIT 10;
```
![](https://s11.postimg.org/m33zjy18z/image.jpg)

#### Tabela Tipo Viatura
```sql
SELECT * FROM tipoviatura LIMIT 10;
```
![](https://s4.postimg.org/o65jl2ovx/image.jpg)

#### Tabela Unidade
```sql
SELECT * FROM unidade LIMIT 10;
```
![](https://s12.postimg.org/r3ggkj8wt/image.jpg)

#### Tabela Viatura
```sql
SELECT * FROM viatura LIMIT 10;
```
![](https://s3.postimg.org/44wwqnlv7/image.jpg)

#### Tabela Usuário
```sql
SELECT * FROM usuario LIMIT 10;
```
![](https://s3.postimg.org/6qgdsy4b7/image.jpg)


## 9.3 SELECT DAS VISÕES COM PRIMEIROS 10 REGISTROS DA VIEW
### Dados Essenciais das Viaturas
```sql
CREATE VIEW dados_essenciais_das_viaturas AS SELECT isalocado, iscbmes, marca, modelo, capagua, cappessoas
FROM viatura
INNER JOIN sco
ON viatura.idsco = sco.idsco
LIMIT 10;
SELECT * FROM dados_essenciais_das_viaturas;
```
![](https://s13.postimg.org/dxdklxp4n/image.jpg)

### Dados Essenciais das Unidades
```sql
CREATE VIEW dados_essenciais_das_unidades AS SELECT unidade.nome, idcomandante, idsubcomandante
FROM unidade
INNER JOIN sco
ON unidade.idsubcomandante = sco.idfuncionariocomando
LIMIT 10;
SELECT * FROM dados_essenciais_das_unidades;
```
![](https://s15.postimg.org/8s9ab8at7/image.jpg)

### Dados Essenciais dos Equipamentos
```sql
CREATE VIEW dados_essenciais_das_equipamentos AS SELECT equipamento.nome, marca, isalocado
FROM equipamento 
INNER JOIN unidade
ON equipamento.idunidade = unidade.idunidade
LIMIT 10;
SELECT * FROM dados_essenciais_das_equipamentos;
```
![](https://s18.postimg.org/w99qjove1/image.jpg)


## 9.4 - LISTA DE CODIGOS DAS FUNÇÕES, ASSERÇOES E TRIGGERS

## 9.4.1 - Justificativa da Trigger
> O Corpo de Bombeiro precisa do histórico dos postos/graduação já ocupados por seus militares, para que não se tenha a necessidade de se inserir manualmente esses dados foi criada essa Trigger, quando o posto do militar é atualizado ela insere um novo registro na tabela HistoricoPostoMilitar contendo o posto antigo. <br>

```sql
CREATE OR REPLACE FUNCTION militar_log_posto()
RETURNS trigger AS '
BEGIN
	IF NEW.idpostograducao <> OLD.idpostograducao THEN
		INSERT INTO historicopostomilitar(id_funcionario, data_saida,id_posto_graduacao)
		VALUES(new.idfuncionario, current_timestamp,OLD.idpostograducao);
	END IF;
	RETURN NEW;
END;
' LANGUAGE plpgsql;
-------------------------------------------------------------------------------------------------
CREATE TRIGGER log_posto_militar
	AFTER UPDATE ON safo_funcionario
	FOR EACH ROW
	EXECUTE PROCEDURE militar_log_posto();
```


## 9.4.2 - Justificativa da Assertion
> Para garantir que um equipamento esteja alocado ou não em uma viatura foi necessário criar essa Assertion, um equipamento alocado deve ter uma viatura associada quando estiver com o campo isAlocado igual a True, e um equipamento livre não tem nenhuma viatura associada quando estiver com o campo isAlocado igual a False. <br>

``` sql
CREATE OR REPLACE FUNCTION checkEquipamentoIsAlocado() 
RETURNS trigger AS '
BEGIN
	IF EXISTS (
		Select E.idequipamento FROM equipamento as E WHERE ((isalocado = FALSE) AND (idviatura IS NOT NULL)) OR ((isalocado = TRUE) AND (idviatura IS NULL))
		)
		THEN RAISE EXCEPTION ''Erro: Um Equipamento deve estar associado a uma viatura na alocacao!'';
	END IF;
	RETURN NULL;
END
'
LANGUAGE plpgsql;
-------------------------------------------------------------------------------------------------------------
CREATE TRIGGER checkEquipamentoIsAlocadoTrigger
	AFTER INSERT OR UPDATE OF isalocado ON equipamento
	FOR EACH ROW 
	EXECUTE PROCEDURE checkEquipamentoIsAlocado();
```



## 9.5 Backup do Banco de Dados <br>

* Especificações do Computador: <br>

> SO: <br>

> * Windows 10 Pro x64 <br>

> Processador: <br>

> * Série: i3-2120 <br>

> * Frequência: 3.30 Ghz <br>

> * Núcleos: 2 <br>

> * Threads: 4 <br>

> * Cache L1: 2 x 32 KB instruction caches / 2 x 32 KB data caches <br>

> * Cache L2: 2 x 256 KB <br>

> * Cache L3: 3 MB <br>

> <br> Memoria RAM: <br>

> * 8GB - 1600Mhz <br>

> * 4GB - 1600Mhz <br>

<br>



* Detalhamento do backup Postgres: <br>

> a) Tempo <br>

> * Tempo: 0:00:25 <br>

> b) Tamanho <br>

> * 77,7 MB <br>

> c) Teste de restauração (backup) <br>

> * O backup foi realizado direto no PgAdmin 3 - Postgres 9.3 <br>

> d) Tempo para restauração <br>	

> * Tempo: 0:00:37 <br>

> e) Teste de restauração (script sql) <br>

> * O restoure foi realizado direto no PgAdmin 3 - Postgres 9.3 <br>

> f) Tempo para restauração (script sql) <br>

> * Tempo: 0:13:34 <br>

<br>


* Detalhamento do backup MySQL: <br>

> a) Tempo <br>

> * Tempo: 0:00:16 <br>

> b) Tamanho <br>

> * 180,0 MB <br>

> c) Teste de restauração (backup) <br>

> * O backup foi realizado direto no Workbench 6.3 - MySQL 5.7 <br>

> d) Tempo para restauração <br>	

> * Tempo: 0:02:40 <br>

> e) Teste de restauração (script sql) <br>

> * O restoure foi realizado direto no Workbench 6.3 - MySQL 5.7 <br>

> f) Tempo para restauração (script sql) <br>

> * Tempo: 0:04:34 <br>

<br>


## 9.6 - APLICAÇAO DE ÍNDICES E TESTES DE PERFORMANCE

Indexes:
```sql
CREATE INDEX viatura_isalocado_unidade ON viatura (idviatura, idunidade);
```
```sql
CREATE INDEX equipamento_isalocado_unidade ON equipamento (idequipamento, idunidade);
```

* Teste 1: Consulta das 5 mil viaturas alocadas em uma unidade qualquer: para testar se houve melhora no tempo de resposta da busca.

> idUnidade, isAlocado (equipamento_isAlocadoUnidade_index): Equipamentos são alocados em viaturas, o evento SCO tem que buscar os equipamentos livres ou alocados em todas as unidades do Espirito Santo, para essa busca é necessário baixo tempo de resposta. 

Selects testados para teste de tempo na busca
```sql
SELECT V.modelo, EQ.nome, UN.nome 
FROM viatura AS V 
JOIN equipamento AS EQ ON V.idviatura = EQ.idviatura
JOIN unidade AS UN ON V.idunidade = UN.idunidade
WHERE  V.isalocado = TRUE AND UN.idunidade > 5 AND UN.idunidade < 8 OR UN.idunidade > 10 AND UN.idunidade < 12
```

Postgres - Sem Index <br>

| Testes | Tempo     |
|--------|-----------|
| Média  | 5036,7 ms |

Postgres - Com Index <br>

| Testes | Tempo     |
|--------|-----------|
| Média  | 5042,2 ms |


MySQL- Sem Index <br>

| Testes | Tempo       |
|--------|-------------|
| Média  | 150177,8 ms |

MySQL- Com Index <br>

| Testes | Tempo       |
|--------|-------------|
| Média  | 138165,8 ms |


* Teste 2: Consulta das 5 mil equipamentos alocados em uma unidade qualquer: para testar se houve melhora no tempo de resposta da busca.

> idUnidade, isAlocado (viatura_isAlocadoUnidade_index) : O evento SCO tem que buscar as viaturas livres ou alocados em todas as unidades do Espirito Santo, para essa busca é necessário baixo tempo de resposta.

Selects testados para teste de tempo na busca
```sql
SELECT V.nome, EQ.marca, UN.nome 
FROM equipamento AS V 
JOIN viatura AS EQ ON V.idviatura = EQ.idviatura
JOIN unidade AS UN ON V.idunidade = UN.idunidade
where V.isalocado = TRUE AND UN.idunidade > 5 AND UN.idunidade < 8 OR UN.idunidade > 10 AND UN.idunidade < 12
```

Postgres - Sem Index <br>

| Testes | Tempo     |
|--------|-----------|
| Média  | 4672,1 ms |

Postgres - Com Index <br>

| Testes | Tempo     |
|--------|-----------|
| Média  | 4858,3 ms |


MySQL - Sem Index <br>

| Testes | Tempo     |
|--------|-----------|
| Média  | 7734,4 ms |

MySQL - Com Index <br>

| Testes | Tempo     |
|--------|-----------|
| Média  | 7679,0 ms |

<br>

Com a aplicação dos índices os acessos aos dados deveriam ser reduzidos. A forma como o índice é montado permite busca em uma parte dos dados. O mais normal é a utilização de árvore binária mantendo os dados ordenados, assim uma busca binária pode ocorrer com complexidade O(logN), com isso você consegue achar uma informação disponível em índice em escala maior com o aumento de dados. 

Exemplo: Se tiver 50 linhas você consegue chegar onde quer em até 7 passos, sem o índice demoraria 50. Com mais de um bilhão de linhas, você alcança o que deseja usando índice em pouco mais de 30 passos. A diferença é absurda.

Com isso esperávamos um ganho absurdo, porem não foi o que se viu. Em vários dos nosso testes verificamos que a aplicação dos índices nas tabelas não fizeram a menor diferença. Meio que as vezes funcionava e as vezes não. Mesmo com a ajuda do professor não conseguimos identificar o motivo. O professor nos deu um dica de que como estávamos utilizando um valor booleano nos index isso poderia ser um motivo pare o não ganho na performasse, porem mesmo realizando esse troca os resultados permaneceram os mesmos, com ganhoa de nos máximo 15ms, então optamos por permanecer somente com o index ser os valores booleanos. Vale lembra que a base de dados foi a mesma nos teste com índices e sem índices, pois criamos um backup do BD sem índices e restauramos em um outro BD e ai aplicamos os índices.

No MySQL acorreu algo muito estranho, o desempenho no primeiro teste foi horrível, mesmo aplicando o OPTIMIZE TABLE e o ANALYZE TABLE não houve ganho na performasse. No segundo teste o desempnho foi mais parecido com o do Postgres, porem mesmo com os index não ocorreu um ganho no desempenho.

No Postgres resetamos a tabela de estatísticas, demos VACUMM e ANALYZE nas tabelas, porem mesmo assim o ganho não mudou em nada.

Todos os teste acima foram feitos com o "PgAdmin 3 - Postgres 9.3" e "Workbench 6.3 - MySQL 5.7".


## 9.7 - ANÁLISE DOS DADOS COM ORANGE

### Orange - Linear Projection
Na imagem abaixo existem 3 eixos, um de capacidade de pessoas em um viatura, outro é o ano e outra de ID de equipe, que caso esse ID exista na tabela significa que a viatura em questão está alocada, e também temos a cor, que mostra a capacidade de água das viaturas. E sim, tem valor nulo nesta tabela, mas isso aí é culpa do CBMES, não podemos fazer muita coisa relacionada a isso.
Bom com esses 3 eixos podemos perceber que os carros que possuem uma capacidade de água estão em sua maioria alocados.

![](https://s22.postimg.org/irqvhu029/BD2.jpg)


### Orange - Scatter Plot
É um plano cartesiano normal, porém a cor nos pontos nesse planos nostras informações a mais. Nesse gráfico nossa intenção era de verificar se as viaturas do CBMES ou as cedidas por terceiros tinha mais capacidade de pessoas e o ano dos carros. Porém como o CBMES não nos mandou sua base de dados real foi necessário utilizar um random para gerar os dados, o que não ficou muito bom pois os dados ficaram bem distribuídos demais.

![](https://s17.postimg.org/n9rie2ulb/BD2_1.jpg)


### Orange - Parallel Coordinates
Nesse gráfico é possível ver a intersecção entre algumas coisas. No nosso caso queríamos ver a intersecção entre ano, capacidade de pessoas e capacidade de água. Nesse gráfico abaixo é possível perceber que viaturas com capacidades de água em 0 e tem intersecção com todos os anos e todas a opções de capacidade de pessoas, já o contrário acontece na capacidade de água em 1000.

![](https://s18.postimg.org/l0rvkqq09/BD2_2.jpg)



# 10 - ATUALIZAÇÃO DA DOCUMENTAÇÃO/ SLIDES E ENTREGA FINAL
Link para os slides: https://docs.google.com/presentation/d/1yO1zWAVczWDSvDWvI-nCPCZpbIuFPCs_20NBqmrpLjk/edit?usp=sharing



# 11 - DIFICULDADES ENCONTRADAS PELO GRUPO
Em relação ao banco de dados, as dificuldades encontradas foram todas possíveis. De inicio o projeto seria um sistema de realocação de recursos, ou seja, todos os dados dos recursos, militar, viaturas e equipamentos já existiriam na basa de dados do CBMES, e o que nos faríamos seria desenvolver um sistema que informaria que recurso Y se encontra alocado em SCO X. Porem aparentemente, mesmo não fazendo sentido, o CBMES não tem uma base de dados das viatura nem equipamentos, sendo assim necessário cadastrar viatura e equipamento, entre algumas outras coisas sem sentido. Alem disso tivemos que seguir um certo modelo de banco que eles já usam, o que acarretou em um banco bem ruim, exemplo disso é a tabela "SAFO_funcionario", cuja a imagem da mesmo se encontra logo abaixo. E uma observação, a imagem abaixo está reduzida, pois a tabela original possui 65 campos!

![](https://s15.postimg.org/e8vkzwdij/BD2_3.jpg)

Enfim, foi um saco trabalhar nesse projeto, e espero nunca mais em minha vida pegar um projeto com órgão publico, e aconselho a outras pessoas a fazerem o mesmo.



# 12 - FORMATAÇÃO NO GIT: https://help.github.com/articles/basic-writing-and-formatting-syntax/