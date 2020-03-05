# Introdução ao ASP.NET MVC
ASP.NET é uma alternativa da microsoft para desenvolvimento aplicações WEB utilizando os recursos que a microsoft disponibiliza na biblioteca .NET. Neste caso, podemos ver o ASP.NET como uma plataforma de desenvolvimento web sob a camada de abstração que o .NET fornece.
Para que a aplicação seja executada, é necessário a utilização de um Web Server que consiga orquestrar os detalhes do protocolo HTTP com as API's do .NET dentro da arquitetura Windows. Este Web Server é o IIS. Um recurso do  próprio windows, e instalado junto com toda a instalação do visual stúdio (versão express).  
Além de tudo isso, temos ainda todos os detalhes da arquitetura MVC. Um padrão de projeto que prega uma separação distinta entre partes de um sistema, que quando aplicada da maneira correta, fornece um alto nível de abstração, baixo acoplamento e alta legibilidade em um sistema.
Bom, a primeira vista, pode parecer muito conteúdo de uma vez. Por isso, vamos com calma e dar um paço por vez. De imediato, é necessário a compreensão plena dos conceitos, de como o ASP.NET funciona, e de todos os detalhes da arquitetura que estamos abordando neste capítulo. 
Após isso, vamos entender melhor conceitos profundos sobre MVC e seus detalhes de abstrações, para que aluno possa entender de fato o conceito e assimilar ainda mais a implementação do mesmo no ASP.NET.  E finalmente, veremos como associar tudo isso com o um banco de dados relacional, a fim de dar mais possibilidades para o aluno desenvolver seus projetos inicias com o ASP.NET. A Seguir, uma breve descrição de alguns conceitos essenciais para iniciarmos nosso curso

## ASP.NET 
O asp.net, é uma plataforma de desenvolvimento web, como dito anteriormente que proporciona uma maneira de desenvolvimento de aplicações que ir˜soo ser executados em um contexto web. Para que uma aplicação web possa de fato funcionar, são necessários vários elementos além do código fonte escrito. São eles:
* Servidor HTTP(S);
* User Agents ( Navegadores );
* Aplicação WEB ( Código Fonte );

No nosso caso, o Servidor HTTP que utilizaremos para estudo é o IIS Express, uma versão do IIS que vem acoplada na ferramenta Visual Studio que utilizaremos. Esse cara, é responsável por lidar com a comunicação entre as pontas, ou seja, entre os clients (User Agents) e o Server ( IIS + Aplicação ).

Os User Agents, são os caras responsáveis por consumir esse serviço, e nos o utilizamos através de navegadores, toda vez que acessamos alguma página web qualquer. 

E por fim, a nossa aplicação, ou seja, o código fonte que escreveremos, será responsável por interpretar o pedido de um User Agent, que será enviada através de uma rede ( internet, LAN , etc ), e chegará até nos via o web server, que no nosso caso é o IIS.

Sendo assim, com o ASP.NET sempre estaremos desenvolvendo algorítimos que serão processados no servidor ( Podendo referir-me a esse senário como Server Side ou Back End), diferentemente do Javascript que será executado sempre no lado de client, ( Front-End ou Client Side ).

O Resultado final de toda aplicação web, de forma genérica, e fornecer conteúdo em HTML / CSS / JavaScript, para que os clientes possam consumi-los.

Apesar de ser muito conteúdo aparentemente desconexo de imediato, com o tempo esses conceitos apresentados de forma bem superficial aqui serão essenciais para que os alunos consigam prosseguir no conteúdo da área e se tornarem profissionais mais especializados.

## MVC (Model View Controller)
O MVC é um padrão de projetos que prevê uma separação de conceitos dentro do sistema que deve ser seguido, a fim que prover uma abstração e aproveitamento do código fonte do Sistema. Assim como o nome sugere, segue o significado de cada Sigla:
* Controller - O Controller é o ponto de entrada de uma requisição web, o mesmo deverá interceptar um requisição realizada, processar as regras de negócio, selecionar uma vizualização adequada ( View ), preencher o modelo ( Model ) que a vizualização necessita e retornar para o usuário.
* View - É a camada de apresentação do sistema. É nela que todos os recursos visuais serão exibidos e disponibilizados para o usuário. Toda view deve ter um modelo para servir de interface para que o funcionamento da mesma não seja acoplado a um determinado controller, e sim a uma forma desacoplada de receber dados.
* Model - São objetos que servem de modelos que contem toda a estrutura necessário para que uma view possa receber os dados do backend, processar a vizualização da mesma e apresentá-las. Serve como uma interface de comunicação entre um Controller e uma View.

Da forma abstrata como estamos apresentando o conceito ao aluno, pode parecer algo bem confuso e sem muito sentido, porém, é importante termos uma ideia pré concebida das teorias para que quando entrarmos na parte prática, além de aprendermos o fazer propriamente dito, outros reforços irão emergir no aprendizado de forma a solucionar os motivos pelos quais as coisa são o que são.

## Requisitos mínimos
Como lista de requisitos mínimo, o aluno deverá ter posse de um computador com o sistema operacional Windows 7 ou mais novo, com uma configuração razoável para a execução do mesmo. Será também necessário, a instalação da ferramenta visual studio community, versão 2015 adiante. A seguir um link de onde encontrar tal ferramenta e baixá-la:
* Visual Stúdio Download: https://visualstudio.microsoft.com/pt-br/downloads/

Será Também necessário a instalação do Microsoft Sql Server versão 2012 em diante, para a parte avançada do curso, onde trataremos da interação entre uma aplicação e um banco de dados relacionais. Segue o Link:
* Microsoft Sql Server: https://www.microsoft.com/pt-br/sql-server/sql-server-downloads

Qualquer problema durante a instalação tente pesquisar no nosso querido Google tal erro, ou em fóruns da própria Microsoft sobre o erro em questão.

