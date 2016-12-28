* [Definição](https://github.com/fabio4209/xml-jaxb-xmlschemas/wiki/Definicao)

* links de referência:   
<https://jaxb.java.net/2.2.11/>   
<http://www.mkyong.com/java/jaxb-hello-world-example/>   
<https://mvnrepository.com/artifact/com.sun.xml.bind/jaxb-ri/2.2.11>   

* Dependencias   
para JDK < 1.6, incluir **“jaxb-api.jar”** e **“jaxb-impl.jar”** no classpath. [link para download da jaxb] (http://jaxb.java.net/)


***
```
<?xml version="1.0" encoding="UTF-8" ?>
<tag atributo="valor">conteúdo da tag</tag>
```

A primeira linha do xml é chamada prólogo
um XML tem seções específicas para fornecimento de instruções de
processamento - ou seja, seções que serão interpretadas por processadores de XML
que, no entanto, não fazem parte dos dados.

diferente de tags regulares de XML(que têm o formato <tag></tag>),
uma instrução de processamento tem o formato <?nome-da-instrução ?>.

