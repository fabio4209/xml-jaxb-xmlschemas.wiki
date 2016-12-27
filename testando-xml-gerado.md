Testando xml gerado

Para testar o formato dos dados que será produzido pelo JAXB, existe uma classe utilitária
chamada javax.xml.bind.JAXB. Ela tem métodos para realizar marshal
(ou seja, transformação das classes Java em XML) e unmarshal (ou seja, transformação
de XML em Java).

```java
public static void main(String[] args) {
    PessoaFisica pessoaFisica = new PessoaFisica();
    pessoaFisica.setCpf("12345678909");
    pessoaFisica.setNome("Alexandre Saudate");
    Endereco endereco = new Endereco();
    endereco.setCep("12345-678");
    pessoaFisica.getEndereco().add(endereco);
    JAXB.marshal(pessoaFisica, System.out);
}
´´´ 
