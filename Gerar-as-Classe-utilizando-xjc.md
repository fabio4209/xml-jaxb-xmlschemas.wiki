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


### Anotações utilizadas na classe

**A anotação @XMLAcessorType**   
Indica para o JAXB qual o mecanismo a ser
utilizado para realizar a tradução dos dados para XML. 
A API disponibiliza quatro formas distintas de acesso:   
• **Por campos:** mapeia todos os atributos de classe, independente de sua visibilidade
e de estarem anotados comanotações do JAXB. Caso não estejammapeados
com nenhuma informação a respeito de nomenclatura, serão mapeados
com o nome do próprio campo. Ficam excluídos desta apenas atributos estáticos
ou que sejam definidos como transient;   
• **Por propriedades:** a engine detecta getters e setters e mapeia todos os pares
encontrados;   
• **Por membros públicos:** mapeia todas os getters e setters que tenham visibilidade
ajustada para public e também todos os atributos de classe públicos.
Este é o padrão, quando nenhum dos outros tipos é definido;   
• **Nenhum:** mapeia apenas os membros que estejam anotados com anotações
do JAXB.

**Anotação @XmlType**    
Utilizada no momento da conversão das classes em XML Schemas.
Ela faz menção direta ao uso de tipos complexos em XML Schemas, e
é utilizada, neste contexto, para descrever o nome do tipo complexo e a ordem das
propriedades (que devem, obrigatoriamente, estar presentes na classe).

**Anotação @XmlElement**    
Utilizada para declarar a propriedade como elemento
(que é o comportamento padrão) e outras propriedades a respeito do elemento, como
a obrigatoriedade de se ter conteúdo, o nome do elemento, valor padrão, etc

**Anotação @XmlSeeAlso**   
Sendo uma classe abstrata, o JAXB precisa saber quais são suas subclasses para
que a engine tenha condições de fazer o mapeamento XML-> Java adequadamente.
Como própria linguagem Java não permite tal detecção, entra em cena a anotação
@XmlSeeAlso, que indica para a engine JAXB quais classes estão relacionadas a esta
(no caso, a classe PessoaFisica, vista anteriormente).
