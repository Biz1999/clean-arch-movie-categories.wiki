||**Buscar todas as categorias**|
|-------------------|-----------------------------------------------------------|
| **Identificador** | UC002 |
| **Atores** | Principal: Usuário |
| **Sumário** | Permitir que o usuário consiga buscar todas as categorias de filmes cadastradas |
| **Complexidade** | Baixa |
| **Pré-Condições** | Não há. Não precisa haver categorias cadastradas |
| **Pós-Condições** | O sistema retorna todas as categorias cadastradas, caso nenhuma esteja cadastrada, retorna uma lista vazia |
| **Ponto de inclusão** | Não há |
| **Ponto de extensão** | Não há |

***

### Fluxo principal

<pre>
1. Usuário acessa o sistema para buscar todas as categoria de filmes cadastradas.
2. Usuário faz a busca na rota para encontrar todas as categorias cadastradas.
3. Sistema retorna todas as categorias cadastradas com nome e disponibilidade.
4. Sistema exibe uma mensagem de sucesso.
</pre>


#### Fluxo alternativo

<pre>
3b. Sistema retorna uma lista vazia, pois nenhuma categoria ainda foi cadastrada.
3b1. Retorna ao passo 4 do fluxo principal.
</pre>
