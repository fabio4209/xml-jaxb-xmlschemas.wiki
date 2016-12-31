Gerar as classes java compatíveis com JAXB a partir dos xml schemas

Explicação sobre a sintaxe do utilitário xjc :
<http://www.thoughts-on-java.org/generate-your-jaxb-classes-in-second/>

**xjc gera classes a partir, e apenas, para os tipos complexos.**

Os tipos simples são usados, normalmente, dentro dos tipos complexos.

Os elementos são usados para composição dos tipos.

```
"C:\Program Files\Java\jdk1.8.0_65\bin\xjc" -d ../java PessoaXMLSchema.xsd
```

------
Sobre a classe gerada

* A anotação @XMLAcessorType indica para o JAXB qual o mecanismo a ser
utilizado para realizar a tradução dos dados para XML.
