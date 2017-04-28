# Configuração dos Empréstimos

> Configuração dos empréstimos é parte da **política de empréstimos da biblioteca em termos numéricos**, armazenada como único registro em sua tabela.

Esse registro, _que somente pode ser editado_, tem apenas três colunas:
* **`pendências`**: número máximo de empréstimos concedidos a cada leitor,
* **`prazo`**: número máximo de dias, _a priori_, para cada empréstimo concedido,
* **`weekdays`**: **<u title="representação de conjunto ordenado como número inteiro">BITMASK</u>** dos dias da semana, _iniciada no domingo_, com atendimento ao público,

que são facilmente editadas via <a href="https://github.com/dekassegui/lux/blob/master/config.html" title="interface ao usuário para configuração de empréstimos">UI da configuração de empréstimos</a> com validação dos valores modificados.

<img src="https://github.com/dekassegui/lux/blob/dekassegui-raw/config.png" alt="UI da configuração de empréstimos" width="350" title="UI da configuração de empréstimos" vspace="20" hspace="100">

As colunas **`prazo`** e **`weekdays`** influem diretamente no cálculo da **`data limite de devolução`**, tal que:

**`data limite de devolução = data de empréstimo + prazo`**

pois, se essa data cair num dia da semana em que não há atendimento ao público ou num feriado, então recalcula a data, _via <u title="algoritmo de força bruta">heurística</u>_, em que seja possível a devolução.

Portanto, o **`prazo efetivo`** pode ser maior que o **`prazo`** _a priori_ e o recálculo invalida eventuais justificativas de atraso porque a data de devolução era inadequada.

Observação: _Detalhes técnicos em_ [cálculo de feriados](https://github.com/dekassegui/lux/blob/master/datum/feriados.sql) _e seu uso no_ [cálculo automático da data limite de devolução](https://github.com/dekassegui/lux/blob/master/datum/criaDB.sql#L680).