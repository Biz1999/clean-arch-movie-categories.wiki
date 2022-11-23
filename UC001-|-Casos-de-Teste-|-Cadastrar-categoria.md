### Tabela de Decisão
|**Cenário**|**01**|**02**|**03**|**04**|**05**|**06**|
|-----------|------|------|------|------|------|------|
| **<i>name</i>** | Válido | Já existente | Válido | Válido | Válido | Não preenchido |
| **<i>available</i>** | Válido | Válido | Já existente | Inválido | Não preenchido | Válido |
| **Resultado** | Categoria cadastrada com sucesso.<br> Código 200 OK| Categoria não cadastrada novamente.<br> Código 200 OK | Categoria cadastrada com sucesso.<br> Código 200 OK | Categoria não cadastrada.<br> Código 400 Bad Request | Categoria não cadastrada.<br> Código 400 Bad Request | Categoria não cadastrada.<br> Código 400 Bad Request |

***

<details><summary><h3>Cenário 01 - Verificar cadastro da categoria com sucesso</h3></summary>
</details>

<details><summary><h3>Cenário 02 - Verificar cadastro de categoria já existente</h3></summary>
</details>

<details><summary><h3>Cenário 03 - Verificar cadastro de categoria com campo <i>available</i> já utilizado</h3></summary>
</details>

<details><summary><h3>Cenário 04 - Verificar exceção ao inserir campo <i>available</i> com tipagem incorreta</h3></summary>
</details>

<details><summary><h3>Cenário 05 - Verificar exceção ao não inserir campo <i>available</i><h3></summary>
</details>

<details><summary><h3>Cenário 06 - Verificar exceção ao não inserir campo <i>name</i></h3></summary>
</details>