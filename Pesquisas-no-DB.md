# Pesquisas no DB

Pesquisar numa tabela do DB, de forma grosseira, nada mais é que:

> _**requisitar uma lista de registros da tabela pesquisada, que satisfazem restrições arbitrárias**_

e cada uma das restrições é expressa como:

  COLUNA **`OPERADOR`** _VALOR_

cabendo ao usuário, digitar o  **`OPERADOR`** , que pode estar implícito e o  _VALOR_  das restrições nas colunas visadas.

## Lista de operadores nas pesquisas

### **REGEX**

Para pesquisar registros cujos valores da(s) coluna(s) seguem um padrão <span title="Perl Compatible Regular Expression"><u>PCRE</u></span> arbitrário.

O operador também pode ser invocado por qualquer uma das <u title="nome alternativo, sinônimo">aliases</u>:

   **`REGEXP`** | **`MATCH`** | **`MATCHES`** | **`IREGEX`** | **`IREGEXP`** | **`IMATCH`** | **`IMATCHES`**

que, prefixada pelo caractere **`I`**, realiza o mesmo procedimento, ignorando o uso de maiúsculas e minúsculas nos valores das colunas pesquisadas e somente está disponível nas interfaces, pois usa a função **_preg_match_** nativa do PHP, documentada em <a href="http://php.net/manual/pt_BR/book.pcre.php">Expressões Regulares Compatíveis com Perl no PHP</a>.

Exemplos de uso:

  **`REGEX .+Mirame[sz].+`**  _procura frases contendo **Mirames** ou **Miramez** entre outras palavras_

  **`IMATCH ^O Livro`** _procura frases iniciadas por **O LIVRO**, indiferente a grafia com letras maiúsculas_...

### **SONAT**

Para pesquisar registros cujos valores da(s) coluna(s), i.e.; palavras componentes, são **semelhantes foneticamente** a alguma palavra componente de frase procurada e quando houver mais de uma, todas as palavras procuradas devem ter uma semelhante entre as palavras da coluna pesquisada.  
Este operador usa a função <a href="https://en.wikipedia.org/wiki/Metaphone">METAPHONE</a> adaptada para o idioma nacional e somente está disponível nas interfaces.

Exemplos de uso:

  **`SONAT alan cardequi`**  _procura frases contendo palavras que soam semelhante às palavras em **Allan Kardec**_

  **`SONAT angelis joana`**  _procura frases contendo palavras que soam semelhante às palavras em **Joana de Ângelis**_

### **SONDX**

Como o anterior, porém usando a função <a href="https://en.wikipedia.org/wiki/Soundex">SOUNDEX</a> que retorna a _chave fonética_ de palavra argumento no Inglês dos Estados Unidos.

### **GLOB**

Para pesquisar registros cujos valores da(s) coluna(s) seguem um padrão <a href="https://pt.wikipedia.org/wiki/Glob_(programa%C3%A7%C3%A3o)">GLOB</a> arbitrário ou alternativamente, apenas o padrão procurado usando <u title="caracteres coringa">wildcards</u> característicos **`[* ?]`** e classes de caracteres.

Exemplos de uso:

  **`GLOB *Mirame[sz]*`**  _procura frases contendo **Miramez** ou **Mirames** em qualquer posição_

  **`*Mirame[sz]*`**  _equivalente a anterior, usando o operador implicitamente_

### **LIKE**

Para pesquisar registros cujos valores da(s) coluna(s) seguem um padrão <a href="http://www.w3resource.com/sql/wildcards-like-operator/wildcards-like-operator.php">LIKE</a> arbitrário ou alternativamente apenas o padrão procurado, usando <u title="caracteres coringa">wildcards</u> característicos **`[% _]`**.  
Este operador, padrão do SQL, é indiferente ao uso de letras maiúsculas e minúsculas.

Exemplos de uso:

  **`LIKE %Mirames%`**  _procura frases contendo **Mirames** em qualquer posição_

  **`%Mirames%`**  _equivalente a anterior, usando o operador implicitamente_

### **IN**

Para pesquisar registros cujo valor da coluna faz parte da lista implícita de palavras seguintes ao operador, por exemplo:  

  **`IN Allan, Chico, Divaldo, André`**

### **NULL**

Para pesquisar registros cujo "conteúdo" da coluna é **nulo**, tal que:
* **nulo** não equivale a **sequência de 1+ espaços em branco**, **nulo** é <u>ausência de conteúdo</u>, o vazio no sentido de: <u>coluna não preenchida</u>.
* O <u title="nome alternativo, sinônimo">alias</u> de **`NULL`** é **`ISNULL`**.
* O operador complementar de **`NULL`** é **`NOTNULL`** , para pesquisar registros cujo "conteúdo" da coluna é **não nulo**.
* Tanto **`NULL`** como **`NOTNULL`** dispensam _VALOR_ , basta digitá-los.

### IS

Operador equivalente ao **`==`** que sempre retorna valor lógico, mesmo que um dos operandos seja **`NULL`**, por exemplo:  

  **`IS romance`**

### **NOT**

Negação lógica de expressão que deve ser declarado antes dos demais operadores, por exemplo:  

  **`NOT IS romance`**

### Operadores lógicos binários

Para pesquisar registro(s) comparando valor da coluna e argumento, com um dos operadores: **`< <= == >= > != <> === !==`** com valor default **`==`** se nenhum operador for declarado, por exemplo:  

  **`== Chico Xavier`**  _procura registro cujo valor da coluna é exatamente igual a **Chico Xavier**_

  **`!= Allan Kardec`**  _procura registro cujo valor da coluna <u>é diferente de</u> **Allan Kardec**_

  **`> 31-12-2016`**  _procura registros cujo valor da coluna (alguma data) é posterior a 31 de dezembro de 2016_

  **`<= 01-11-2016`**  _procura registros cujo valor da coluna (alguma data) é anterior inclusive a 1 de novembro de 2016_

## Observações
* Os nomes dos operadores estão grafados com letras maiúsculas, mas pode-se usar letras minúsculas e até misturar seu uso.
* Todos os operadores estão disponíveis em todas as colunas de todas as tabelas do DB e as restrições montadas para cada coluna são combinadas via **`AND`** (conector lógico).