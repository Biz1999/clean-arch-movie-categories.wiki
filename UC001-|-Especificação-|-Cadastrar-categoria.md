||**Cadastrar categoria**|
|-------------------|-----------------------------------------------------------|
| **Identificador** | UC001 |
| **Atores** | Principal: Usuário |
| **Sumário** | Permitir que o usuário consiga cadastrar uma nova categoria de filme |
| **Complexidade** | Baixa |
| **Pré-Condições** | O usuário deve informar o nome da categoria e disponibilidade dela |
| **Pós-Condições** | Categoria cadastrada e pode ser retornada através da busca de categorias |
| **Ponto de inclusão** | Não há |
| **Ponto de extensão** | Não há |

***

### Fluxo principal

<pre>
1. Usuário acessa o sistema para cadastrar uma categoria de filmes.
2. Usuário informa o nome da categoria (campo <i>name</i>) e a disponibilidade (campo <i>available</i>).
3. Sistema cadastra categoria.
4. Sistema exibe uma mensagem de sucesso.
</pre>


#### Fluxo alternativo

<pre>
2b. Usuário informa o nome de categoria já existente e a disponibilidade (campo <i>available</i>).
2b1. Sistema não cadastra novamente a categoria, pois já existe.
2b2. Retorna ao passo <b>4</b> do fluxo principal.
</pre>


#### Fluxos de exceção

<pre>
2c. Usuário informa o nome de categoria (campo <i>name</i>), e a disponibilidade (campo <i>available</i>) com tipo <i>double</i> ou <i>string</i> diferente de <i>"true"</i> e <i>"false"</i>.
2c1. Sistema não cadastra a categoria, e exibe uma mensagem de erro de que não conseguiu deserializar o objeto.
2c2. Retorna ao passo <b>1</b> do fluxo principal.

2d. Usuário informa o nome de categoria (campo <i>name</i>), e não preenche o campo disponibilidade (campo <i>available</i>).
2d1. Sistema não cadastra a categoria, e exibe uma mensagem de erro com a informação que o campo <i>available</i> não pode ser nulo.
2d2. Retorna ao passo <b>1</b> do fluxo principal.

2e. Usuário não preenche o nome de categoria (campo <i>name</i>), e preenche o campo disponibilidade (campo <i>available</i>).
2e1. Sistema não cadastra a categoria, e exibe uma mensagem de erro com a informação que o campo <i>name</i> não pode ser nulo.
2e2. Retorna ao passo <b>1</b> do fluxo principal.
</pre>
