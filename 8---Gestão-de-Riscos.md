#Introdução a Gerência de Riscos

Citando a própria MPS, "O propósito do processo Gerência de Riscos é identificar, analisar, tratar, monitorar e reduzir continuamente os riscos em nível organizacional e de projeto".

Dados o que a Gerência de Riscos se propõe, existem resultados esperados. Dado o que se espera, nosso projeto utilizou dos seguintes GRI:

* GRI 2. As origens e as categorias de riscos são determinadas e os parâmetros usados para analisar riscos, categorizá-los e controlar o esforço da gerência de riscos são definidos; 

* GRI 3. As estratégias apropriadas para a gerência de riscos são definidas e implementadas; 

* GRI 6. Planos para a mitigação de riscos são desenvolvidos; 

Em relação aos atributos RAP são eles: 

* RAP 8.   A comunicação entre as partes interessadas no processo é planejada e executada de forma a garantir o seu envolvimento; 

* RAP 6.   (A   partir   do   nível   E)   Os   papéis   requeridos, responsabilidades   e autoridade   para execução   do   processo   definido   são   atribuídos   e comunicados; 

#Descrição

O Gerenciamento de Riscos de Software consiste em avaliar e controlar os riscos que afetam o projeto, processo ou produto de software. A melhor maneira de descobrir os riscos   é   definir, inicialmente, os   objetivos   e   metas   do   projeto.

Esse processo tem como objetivo básico observar o que pode dar errado e auxiliar nas tomadas decisões. A seguir é apresentada a visão geral do gerenciamento de riscos com os seguintes itens:

* Planejamento do gerenciamento de risco: o processo de definição de como conduzir as atividades do gerenciamento de risco;

* Identificação dos riscos: processo de determinação de quais riscos podem afetar o projeto e documentação de suas características;

* Análise qualitativa dos riscos: processo de priorização dos riscos para análise ou ação adicional através da avaliação e combinação de sua probabilidade de ocorrência e impacto;

* Análise quantitativa dos riscos: o processo de analisar numericamente o efeito dos riscos identificados nos objetivos gerais do projeto;

* Planejamento de respostas aos riscos: processo de desenvolvimento de opções e ações para aumentar oportunidades e reduzir ameaças aos objetivos do projeto;

* Monitoramento e controle de riscos: processo de implementação de planos de respostas aos riscos, acompanhamento dos riscos identificados, monitoramento dos riscos residuais, identificação de novos riscos, e avaliação da eficácia do processo de risco durante todo o projeto. 

# Identificação dos Riscos

A etapa de identificação dos riscos se encontra no planejamento do projeto, porém também é uma atividade a ser executada durante todo o desenvolvimento, só que em menor grau de detalhe.

Para uma boa identificação de riscos, pode-se fazer uso de tabelas ou planilhas para listá-los, podemos classificá-los como riscos externos (Tabela 1) e internos (Tabela 2), é claro que cada organização é diferente e vai identificar riscos particulares ao seu projeto, contudo é bom ter uma boa base para iniciar o processo de identificação.

![](https://s18.postimg.org/xt1p2f7d5/Captura_de_tela_de_2016_11_20_21_36_39.png)

![](https://s11.postimg.org/43ou10skz/Captura_de_tela_de_2016_11_20_21_38_39.png)

# Planejamento de resposta

O planejamento de resposta de risco é uma carta que o responsável pelo projeto tem na manga, se bem utilizada os problemas podem ser minimizados, o planejamento nada mais é do que se precaver para o caso de o risco se tornar realidade. Um item importante do planejamento de resposta é a exatidão, não é possível prever tudo o que pode acontecer durante o andamento do projeto, principalmente os riscos externos relacionados a causas naturais, mas a resposta exata de o que fazer em determinados casos ou tipos de casos pode evitar muita dor de cabeça.

Alguns tópicos abaixo podem ser usados para o planejamento de resposta:

* Identificar riscos, causas, descrição, categoria e como pode afetar o andamento do projeto;

* Mapear o responsável por cada risco;

* Documentar o resultado dos processos de análise quantitativa e qualitativa de riscos;

* Para acordos de resposta são inclusos transferir, evitar, aceitar ou migrar, o acordo é feito para cada plano de resposta;

* Qual ação específica deve ser tomada para implantar o planejamento de resposta;

* Qual o orçamento e tempo para as respostas;

* Planos de contingência e retrocesso.

# Monitoração e controle

Os riscos não são estáticos, durante a fase de desenvolvimento de um projeto de software, pode haver mudança nos níveis de risco, um problema que no planejamento era aparentemente pequeno pode se tornar um impeditivo para alguma tarefa importante, por esse motivo existe a monitoração e controle.

Um programa de computador assim como um automóvel, precisa de manutenção, assim também é o gerenciamento de riscos, a cada marco do projeto faz-se necessário reavaliar a criticidade dos problemas presentes e futuros. Durante todo o projeto, o monitoramento e controle está presente (Figura 2).

![](https://s14.postimg.org/zfisa4uup/Captura_de_tela_de_2016_11_20_21_58_16.png)

# Riscos Ocorridos - O que aconteceu?
No desenvolvimento de nosso projeto estamos utilizando o modelo incremental.
No início do projeto planejamos e definimos tudo que deveria ser feito, definimos como seria todo o projeto, porem nada documentado, fizemos isso no “boca a boca”.

Após isso definimos o mini mundo, a motivação, o escopo do projeto para entendermos o que iriamos implementar ou não, fizemos previamente o diagrama de classe e uns de casos de uso bem básicos, modelamos o banco - que na época era em MySQL pois ainda estávamos com a ideia de um projeto Web - chegamos a fazer as telas, as classes e os DAO em PHP. Até ai estávamos utilizando o Modelo em Cascata.

Com o tempo percebemos que a escolha de um projeto Web foi um grande erro, pois subestimamos a dificuldade do desenvolvimento Web e superestimamos a curva de aprendizado dos membros do grupo em relação ao desenvolvimento Web. Acabou que ainda tentamos utilizar um freamework brasileiro de Java para Web chamado VRaptor 4, porem o desenvolvimento Web com Java se mostrou mais complicado ainda, com isso trocamos para Java Desktop, passamos o banco para Postgres e passamos as classes, telas e DAO’s para Java.

De início achávamos que a comunicação com o CBMES e o fornecimento dos dados seriam coisas tranquilas, no entanto não foi o que aconteceu. Tivemos problemas em de comunicação até entre os membros do grupo - talvez grande parte do motivo seja o fato que os 4 integrantes estejam trabalhando e faltava tempo para reuniões semanais – o que acarretou que alguns membros entenderam algumas de um jeito e outros de outro jeito.

Já que não participamos da reunião com o CBMES acabamos criando um cenário onde só somente um integrante do grupo entendeu realmente os requisitos do sistema, sabendo disso corremos o risco com atrasos de especificações e até a paralisação do projeto caso aconteça algo com esse membro em questão. No fim das contas esses membros se acidentando.

##Tabela de Riscos

A tabela à seguir apresenta os riscos para o projeto, feita numa adaptação da abordagem apresentada por Sommerville para melhor atender as necessidades do nosso projeto. Os valores de probabilidade e impacto vão de 1 à 10, sendo 1 muito baixo e 10 muito alto.

![](https://s17.postimg.org/carkyna4f/tabela_de_riscos.png)

# Riscos Ocorridos - O que deveríamos ter feito para evitar os risco ocorridos?
Deveríamos ter arrumando alguma forma de nos reunirmos com o CBMES, e não somente um membro do grupo, pois assim o conhecimento total do projeto estaria distribuído entre os membros do grupo, sendo assim diminuído o risco existente em relação a saída de um membro – por algum motivo – do grupo.

Não deveríamos, de maneira alguma, ter subestimado a dificuldade do desenvolvimento Web, sendo que todos os integrantes do grupo não tinham experiência com esse tipo de tecnologia, ou seja, assumimos o risco de ter que trocar de tecnologia, o que acabou acontecendo duas vezes. Dado o fato de que os quatros integrantes estão atualmente trabalhando, faltava tempo para reuniões semanais, ou para manter as disciplinas do semestre em dia e aprender a desenvolver com uma nova tecnologia, por isso deveríamos ter permanecidos desde o início em uma tecnologia que de certa forma temos conhecimento mais abrangente.

Outra coisa que deveríamos ter feito são as reuniões semanais, mesmo que os quatro membros do grupos estivessem sem tempos deveríamos ter feito reunião semanais mesmo que por Skype ou Hangouts. Isso iria deixar mais claro se todos os membros do grupo estão entendendo o projeto de forma igual, e se estão em sintonia com os outros membros.


# Plano de Contingência - O que fizemos?
A primeira ação tomada para evitar atrasos no processo de desenvolvimento foi a troca de plataforma logo no início, todos os integrantes do grupo tiveram dificuldades com as tecnologias Web, decidimos então mudar para a plataforma Desktop, utilizando tecnologias que todos dominavam. O escopo do sistema estava muito grande, então foi necessário reduzi-lo para que tivéssemos condições de entregar o sistema no prazo. Um integrante do grupo se acidentou e ficamos dependentes do mesmo para tirar dúvidas, a saída encontrada para não parar o projeto foi listar as dúvidas em tópicos para que ele pudesse saná-las mesmo em distância.

##Tabela com as propostas para solução e mitigação de riscos

![](https://s18.postimg.org/6h4kkyqhl/plano_de_contigencia.png)



# REFERÊNCIAS

#### SOFTEX. MPS.BR - Melhoria de Processo do Software Brasileiro: Guia Geral MPS de Software. Disponível em: <http://www.softex.br/wp-content/uploads/2013/07/MPS.BR_Guia_Geral_Software_2012-c-ISBN-1.pdf>. Acesso em: 25 out 2016.

#### SOMMERVILLE, Ian. Engenharia de Software. 6 ed. São Paulo: Addison Wesley, 2006.

#### http://www.devmedia.com.br/gerencia-de-riscos-em-desenvolvimento-de-software/28506

#### http://www.devmedia.com.br/riscos-em-projetos-de-software-com-pmbok/31159