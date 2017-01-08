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

```java
@XmlAccessorType(XmlAccessType.FIELD)
@XmlType(name = "Pessoa", propOrder ={"nome", "endereco"})
@XmlSeeAlso({PessoaFisica.class})

public abstract class Pessoa{

    @XmlElement(required = true)
    protected String nome;

    protected List<Endereco> endereco;

    @XmlAttribute(name = "id")
    protected Long id;

    // getters e setters

}
```

Como você pode notar, a classe Pessoa é abstrata. Isto é devido ao fato de o tipo
complexo ter sido declarado tambémcomo abstrato, e as duas coisas são equivalentes
em cada contexto (isto é, uma classe abstrata não poder ser instanciada, em Java, e
um tipo complexo não poder ser diretamente utilizado em XML).

* A anotação @XMLAcessorType indica para o JAXB qual o mecanismo a ser
utilizado para realizar a tradução dos dados para XML.
