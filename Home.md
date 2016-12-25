Definição:

Trata-se de arquivos capazes de descrever o formato que um determinado XML deve ter (lembre-se, XML é flexível a ponto de permitir qualquer informação). Um XML Schema, como um todo, é análogo à definição de classes em Java: define-se os pacotes (que, em um XML Schema, são definidos como namespaces) e as **classes, propriamente ditas (que, em XML Schemas, são os tipos)**. Utiliza-se XML Schemas para que tanto o cliente quanto o servidor tenham um “acordo” a respeito do que enviar/receber (em termos da estrutura da informação).



xjc gera classes a partir, e apenas, para os tipos complexos.

Os tipos simples são usados, normalmente, dentro dos tipos complexos.

Os elementos são usados para composição dos tipos.

```javascript
codigo
```javascript