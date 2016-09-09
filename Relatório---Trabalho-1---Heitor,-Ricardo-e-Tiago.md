# Sistema de Controle de Disponibilidade do CBMES

## 1 - GESTÃO DE REQUISITOS

### 1.1	- Apresentação da Necessidade do Projeto

Este documento irá apresentar a documentação do sistema para a implementação de um controle de Disponibilidade de efetivo, material e viaturas visando o controle em tempo real de utilização destes. O sistema tem por propósito disponibilizar em tempo real a situação de efetivo materiais e viaturas para subsidiar a tomada de decisões em casos de eventos de grande vulto (grandes incêndios, desabamentos, fortes chuvas, enchentes etc) na formação do Sistema de Comando de Incidentes (SCO) - estrutura não convencional durante o atendimento rotineiro - baseado nas informações que são atualizadas diariamente pelas equipes ao assumirem o serviço, pelos almoxarifes das unidades e pela diretoria de operações.

### 1.2	- Especificação dos Requisitos

O Corpo de Bombeiros Militar do Estado do Espírito Santo - CBMES, após reestruturação interna, necessita de um sistema interno eficaz para gerenciar pessoas, materiais e viaturas durante o acontecimento de uma grande ocorrência emergencial que fuja do modelo rotineiro de atendimento. É necessário realizar os controles de acordo com as alocações em Unidades Operacionais e para seu cadastro é necessário informar o Nome da Unidade, Localização, e as informações de Nome, Posto e Telefone tanto do Comandante quanto do Subcomandante. 

Uma Unidade Operacional possui pessoas, viaturas e materiais que podem compor um Recurso Operacional. Para cadastrar uma Pessoa deve-se informar o Número Funcional, Nome, Posto/Graduação, Telefone, Especializações que possui, Categoria da Carteira de motorista, se é condutor de Veículo de Emergência e se é Operador de Viaturas. De uma viatura é necessário informar o prefixo da viatura, estado (disponível/em manutenção/cautelada/empenhada), tipo da viatura, capacidade de pessoas, tipo de combustível e lista de equipamentos que possui. De um equipamento é necessário informar seu Nome,  estado (disponível/em manutenção/cautelado/empenhado)  Marca e Descrição.

Um Recurso Operacional é cadastrado para uma unidade e pode ser composto por uma ou mais Pessoas, equipamentos e/ou viaturas. A Diretoria de Operações pode compor um ou mais Sistema de Comando de Operações (SCO) durante a ocorrência de um grande evento. Para compor o SCO a diretoria verifica dentre os Recursos Operacionais, Pessoas, Viaturas e Equipamentos de uma Unidade Operacional de sua escolha e realiza a atribuição deste Recurso apara o SCO a ser montado. Para cadastrar um SCO é necessário informar o Nome do Evento, Nome e telefone do Comandante, Nome e telefone responsável pela Logística.

O sistema deverá ser web para facilitar o acesso e possuir uma fácil utilização.

### 1.3	- Diagramas para exemplificar o Domínio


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
Heitor irá fazer.

### 2.2	- Definição da Arquitetura de Software

### 2.3	- Descrição da Tecnologia Utilizada

### 2.4	- Telas do Sistema
	Se não me engano ricardo já havia começado a fazer no balsamik moockup.





* [AngularJS] - HTML enhanced for web apps!
* [Ace Editor] - awesome web-based text editor
* [markdown-it] - Markdown parser done right. Fast and easy to extend.
* [Twitter Bootstrap] - great UI boilerplate for modern web apps
* [node.js] - evented I/O for the backend
* [Express] - fast node.js network app framework [@tjholowaychuk]
* [Gulp] - the streaming build system
* [keymaster.js] - awesome keyboard handler lib by [@thomasfuchs]
* [jQuery] - duh

And of course Dillinger itself is open source with a [public repository][dill]
 on GitHub.

### Installation

Dillinger requires [Node.js](https://nodejs.org/) v4+ to run.

Download and extract the [latest pre-built release](https://github.com/joemccann/dillinger/releases).

Install the dependencies and devDependencies and start the server.

```sh
$ cd dillinger
$ npm install -d
$ node app
```

For production environments...

```sh
$ npm install --production
$ npm run predeploy
$ NODE_ENV=production node app
```

### Plugins

Dillinger is currently extended with the following plugins

* Dropbox
* Github
* Google Drive
* OneDrive

Readmes, how to use them in your own application can be found here:

* [plugins/dropbox/README.md] [PlDb]
* [plugins/github/README.md] [PlGh]
* [plugins/googledrive/README.md] [PlGd]
* [plugins/onedrive/README.md] [PlOd]

### Development

Want to contribute? Great!

Dillinger uses Gulp + Webpack for fast developing.
Make a change in your file and instantanously see your updates!

Open your favorite Terminal and run these commands.

First Tab:
```sh
$ node app
```

Second Tab:
```sh
$ gulp watch
```

(optional) Third:
```sh
$ karma start
```
#### Building for source
For production release:
```sh
$ gulp build --prod
```
Generating pre-built zip archives for distribution:
```sh
$ gulp build dist --prod
```
### Docker
Dillinger is very easy to install and deploy in a Docker container.

By default, the Docker will expose port 80, so change this within the Dockerfile if necessary. When ready, simply use the Dockerfile to build the image.

```sh
cd dillinger
npm run-script build-docker
```
This will create the dillinger image and pull in the necessary dependencies. Moreover, this uses a _hack_ to get a more optimized `npm` build by copying the dependencies over and only installing when the `package.json` itself has changed.  Look inside the `package.json` and the `Dockerfile` for more details on how this works.

Once done, run the Docker image and map the port to whatever you wish on your host. In this example, we simply map port 8000 of the host to port 80 of the Docker (or whatever port was exposed in the Dockerfile):

```sh
docker run -d -p 8000:8080 --restart="always" <youruser>/dillinger:latest
```

Verify the deployment by navigating to your server address in your preferred browser.

```sh
127.0.0.1:8000
```

#### Kubernetes + Google Cloud

See [KUBERNETES.md](https://github.com/joemccann/dillinger/blob/master/KUBERNETES.md)


#### docker-compose.yml

Change the path for the nginx conf mounting path to your full path, not mine!

### N|Solid and NGINX

More details coming soon.


### Todos

 - Write Tests
 - Rethink Github Save
 - Add Code Comments
 - Add Night Mode

License
----

MIT


**Free Software, Hell Yeah!**

[//]: # (These are reference links used in the body of this note and get stripped out when the markdown processor does its job. There is no need to format nicely because it shouldn't be seen. Thanks SO - http://stackoverflow.com/questions/4823468/store-comments-in-markdown-syntax)


   [dill]: <https://github.com/joemccann/dillinger>
   [git-repo-url]: <https://github.com/joemccann/dillinger.git>
   [john gruber]: <http://daringfireball.net>
   [@thomasfuchs]: <http://twitter.com/thomasfuchs>
   [df1]: <http://daringfireball.net/projects/markdown/>
   [markdown-it]: <https://github.com/markdown-it/markdown-it>
   [Ace Editor]: <http://ace.ajax.org>
   [node.js]: <http://nodejs.org>
   [Twitter Bootstrap]: <http://twitter.github.com/bootstrap/>
   [keymaster.js]: <https://github.com/madrobby/keymaster>
   [jQuery]: <http://jquery.com>
   [@tjholowaychuk]: <http://twitter.com/tjholowaychuk>
   [express]: <http://expressjs.com>
   [AngularJS]: <http://angularjs.org>
   [Gulp]: <http://gulpjs.com>

   [PlDb]: <https://github.com/joemccann/dillinger/tree/master/plugins/dropbox/README.md>
   [PlGh]:  <https://github.com/joemccann/dillinger/tree/master/plugins/github/README.md>
   [PlGd]: <https://github.com/joemccann/dillinger/tree/master/plugins/googledrive/README.md>
   [PlOd]: <https://github.com/joemccann/dillinger/tree/master/plugins/onedrive/README.md>