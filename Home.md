<html>
<header>
<h1> Aplicação Servlets e WebService <h1>
</header>

<body>

<p align="justify">
A aplicação utiliza dois conceitos Web Service e Servlets, ambos feitos em java com a IDE Netbeans, o bancos de dados é alimentado pela aplicação Servlets usada como BackEnd e a webService é o meio usado para disponibilizar os dados para serem consumidos. Ao ser executada a aplicação vai gerar um arquivo XML chamado application.wadl que será usado para consumir os dados através das urls, neste arquivo contém os métodos públicos (post, put, get e etc) e o caminho do localhost . Nesta aplicação estão disponíveis três métodos: GetList (lista de pedidos) e o VerificaID (recebe um id e retorna um pedido).


Neste endereço roda o servlets que vai receber as requisições de uma aplicação front-end 
http://localhost:8080/AplicacaoWebVersao1/CodServidor

Neste endereço, o webservice gera um arquivo XML com todos os dados que o client precisa saber para consumí-lo

URL: http://localhost:8080/AplicacaoWebVersao1/webresources/application.wadl?detail=true

No acesso local, basta substituir o trecho localhost pelo o IP da maquina

Quanto ao possibilidade de rodar a aplicação na nuvem, ainda está sendo estudada.
</p>

</body>
</html>