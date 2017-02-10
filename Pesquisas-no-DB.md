# Pesquisas no DB

## Lista de operadores nas pesquisas

_Todos os operadores estão disponíveis em todas as colunas de todas as tabelas do DB e as restrições montadas para cada coluna são combinadas via_ `AND` _(conector lógico)._

### **REGEX** [**REGEXP** | **MATCH** | **MATCHES**]

Para pesquisar registros cujos valores da(s) coluna(s) seguem um padrão <span title="Perl Compatible Regular Expression"><u>PCRE</u></span> arbitrário. Quando o operador for prefixado pelo caractere **I**, realizará o mesmo procedimento ignorando o uso de maiúsculas e minúsculas nos valores das colunas pesquisadas.  
Este operador somente está disponível nas interfaces, pois usa a função **_preg_match_** nativa do PHP.

### **SONAT**

Para pesquisar registros cujos valores da(s) coluna(s), i.e.; palavras componentes, são **semelhantes foneticamente** a alguma palavra componente de frase procurada e quando houver mais de uma, todas as palavras procuradas devem ter uma semelhante entre as palavras da coluna pesquisada.  
Este operador usa a função _METAPHONE_ adaptada para o idioma nacional e somente está disponível nas interfaces.

### **SONDX**

Como o anterior, porém usando a função _SOUNDEX_ que retorna a _chave fonética_ de palavra argumento no idioma Inglês dos Estados Unidos.

### **GLOB**

Para pesquisar registros cujos valores da(s) coluna(s) seguem um padrão GLOB arbitrário ou alternativamente, apenas o padrão procurado, usando wildcards característicos `[* ?]` e classes de caracteres.

### **LIKE**

Para pesquisar registros cujos valores da(s) coluna(s) seguem um padrão LIKE arbitrário ou alternativamente, apenas o padrão procurado, usando wildcards característicos `[% _]`.  
Observação: Este operador é indiferente ao uso de letras maiúsculas e minúsculas.

### **IN**

Para pesquisar registros cujo valor da coluna faz parte da lista implícita de palavras seguintes ao operador.

### **NULL** [**ISNULL**], **NOTNULL**

Para pesquisar registros cujo "conteúdo" da coluna é **nulo** ou **não nulo**.

### IS

Operador equivalente ao `==` que sempre retorna valor lógico, mesmo que um dos operandos seja NULL.

### **NOT**

Negação lógica de expressão que deve ser declarado antes dos demais operadores.

### Operadores lógicos binários

Para pesquisar registro(s) comparando valor da coluna e argumento, com um dos operadores: `< <= == >= > != <> === !==` com valor default `==` se nenhum operador for declarado.
