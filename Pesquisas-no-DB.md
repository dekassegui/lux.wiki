# Pesquisas no DB

## Lista de operadores nas pesquisas

_Todos os operadores estão disponíveis em todas as colunas de todas as tabelas do DB._

### **REGEX** (_**REGEXP**_ | _**MATCH**_ | _**MATCHES**_)

Para pesquisar registros cujos valores da(s) coluna(s) seguem um padrão <span title="Perl Compatible Regular Expression"><u>PCRE</u></span> arbitrário, que prefixados pelo caractere **I**, realizam o mesmo procedimento ignorando o uso de maiúsculas e minúsculas nos valores das colunas pesquisadas.

### **SONAT**

Para pesquisar registros cujos valores da(s) coluna(s), i.e.; palavras componentes, são **semelhantes foneticamente** a alguma palavra ou palavras componentes de frase e neste caso, todas as palavras procuradas devem ter uma semelhante entre as palavras da coluna pesquisada.  
Este operador usa a função _METAPHONE_ adaptada para o idioma nacional.

### **SONDX**

Como o anterior, porém usando a função _SOUNDEX_ que retorna a _chave fonética_ de palavra argumento no idioma Inglês dos Estados Unidos.

### **GLOB**

Para pesquisar registros cujos valores da(s) coluna(s) seguem um padrão GLOB arbitrário.

### **LIKE**

Para pesquisar registros cujos valores da(s) coluna(s) seguem um padrão LIKE arbitrário.

### **IN**

Para pesquisar registros cujo valor da coluna faz parte da lista de palavras seguintes ao operador.

### **NULL** (_**ISNULL**_), **NOTNULL**

Para pesquisar registros cujo "conteúdo" da coluna é **nulo** ou **não nulo**.

### IS

Operador equivalente ao **==** que sempre retorna valor lógico, mesmo que um dos operandos seja NULL.

### **NOT**

Negação lógica de expressão, deve ser declarado antes dos demais operadores.