**TODO:** Mostrar como seria um xml que seguisse esse schema

As observações listadas abaixo tem como referência o código desse repositório.

* Tomando como referência a informação do targetNamespace do cabeçalho `targetNamespace="http://www.pessoal.com.br/PessoaXMLSchema"`,  
pode-se dizer que as classes java referentes a esse schema estão localizadas no pacote br.com.pessoal.pessoaxmlschema

* Os tipos simples são usados, normalmente, dentro dos tipos complexos.   
Ex.: O tipo "CPF" é um tipo simples que foi criado para ser um elemento do tipo complexo "PessoaFisica".

* `abstract="true"` quer dizer que o tipo "Pessoa" é um supertipo é pode ser extendido, por exemplo, por um subtipo "PessoaFisica".

* Os elementos são usados para composição dos tipos. 

* `type="tns:CPF"`, tns é o namespace definido no cabeçalho.



### Regras para criação do cabeçalho

A tag de cabeçalho deve conter, obrigatoriamente:

1 - a referência para o XML Schema `http://www.w3.org/2001/XMLSchema`   
2 - o atributo targetNamespace, que aponta qual deve ser o namespace
utilizado pelo XML que estiver sendo validado por este XML Schema.   
3 - Por convenção, o próprio namespace é referenciado no documento através da declaração
xmlns:tns, indicando que o prefixo tns poderá ser utilizado no escopo
deste XML Schema (esse item não é obrigatório)

