Gerar as classes java a partir dos xml schemas

**xjc gera classes a partir, e apenas, para os tipos complexos.**

Os tipos simples são usados, normalmente, dentro dos tipos complexos.

Os elementos são usados para composição dos tipos.

```
xjc" -d ../java PessoaXMLSchema.xsd
```