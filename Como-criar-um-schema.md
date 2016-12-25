**TODO:** Mostrar como seria um xml que seguisse esse schema

As observações listadas abaixo tem como referência o código desse repositório.

* Com referência a informação do cabeçalho `targetNamespace="http://www.pessoal.com.br/PessoaXMLSchema"`,  
pode-se dizer que as classes java estão localizadas no pacote br.com.pessoal.pessoaxmlschema

* Os tipos simples são usados, normalmente, dentro dos tipos complexos.   
Ex.: O tipo "CPF" é um tipo simples que foi criado para ser um elemento do tipo complexo "PessoaFisica".

* `abstract="true"` quer dizer que o tipo "Pessoa" é um supertipo é pode ser extendido, por exemplo, por um subtipo "PessoaFisica".

* Os elementos são usados para composição dos tipos. 

* `type="tns:CPF"`, tns é o namespace definido no cabeçalho.

