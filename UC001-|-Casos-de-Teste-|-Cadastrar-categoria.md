### Tabela de Decisão
|**Cenário**|**01**|**02**|**03**|**04**|**05**|**06**|
|-----------|------|------|------|------|------|------|
| **<i>name</i>** | Válido | Já existente | Válido | Válido | Válido | Não preenchido |
| **<i>available</i>** | Válido | Válido | Já existente | Inválido | Não preenchido | Válido |
| **Resultado** | Categoria cadastrada com sucesso.<br> Código 200 OK| Categoria não cadastrada novamente.<br> Código 200 OK | Categoria cadastrada com sucesso.<br> Código 200 OK | Categoria não cadastrada.<br> Código 400 Bad Request | Categoria não cadastrada.<br> Código 400 Bad Request | Categoria não cadastrada.<br> Código 400 Bad Request |

***

<details><summary><h3>Cenário 01 - Verificar cadastro da categoria com sucesso</h3></summary>

1. Reiniciar aplicação <i>spring boot</i>
2. Cadastrar categoria no <i>endpoint</i> **POST netflix/v1/category** com <i>body</i>:
   * preencher o campo "<i>name</i>" = Drama
   * preencher o campo "<i>available</i>" = true
   * ```json
     {
         "name": "Drama",
	     "available": true
     }
     ```

***

**Resultado**

✅ Criação da categoria com código de status 200 OK

print

✅ Categoria retornada com sucesso com código de status 200 OK

print

</details>

<details><summary><h3>Cenário 02 - Verificar cadastro de categoria já existente</h3></summary>

1. Reiniciar aplicação <i>spring boot</i>
2. Cadastrar categoria no <i>endpoint</i> **POST netflix/v1/category** com <i>body</i>:
   * preencher o campo "<i>name</i>" = Drama
   * preencher o campo "<i>available</i>" = true
   * ```json
     {
         "name": "Drama",
	     "available": true
     }
     ```
3. Cadastrar novamente categoria no <i>endpoint</i> **POST netflix/v1/category** com <i>body</i>:
   * preencher o campo "<i>name</i>" = Drama
   * preencher o campo "<i>available</i>" = false
   * ```json
     {
         "name": "Drama",
	     "available": false
     }
     ```
4. Buscar categoria no <i>endpoint</i> **GET netflix/v1/category**

***

**Resultado**

✅ Recriação da categoria com código de status 200 OK

print

✅ Categoria não cadastrada novamente, pois não houve mudança no campo _available_

print

</details>

<details><summary><h3>Cenário 03 - Verificar cadastro de categoria com campo <i>available</i> já utilizado</h3></summary>

1. Reiniciar aplicação <i>spring boot</i>
2. Cadastrar categoria no <i>endpoint</i> **POST netflix/v1/category** com <i>body</i>:
   * preencher o campo "<i>name</i>" = Drama
   * preencher o campo "<i>available</i>" = true
   * ```json
     {
         "name": "Drama",
	     "available": true
     }
     ```
3. Cadastrar novamente categoria no <i>endpoint</i> **POST netflix/v1/category** com <i>body</i>:
   * preencher o campo "<i>name</i>" = Horror
   * preencher o campo "<i>available</i>" = true
   * ```json
     {
         "name": "Horror",
	     "available": true
     }
     ```
4. Buscar categoria no <i>endpoint</i> **GET netflix/v1/category**

***

**Resultado**

❌ Teste interrompido no passo **3**.<br>
❌ Categoria não pode ser criada porque o campo _available_ está definido como único.<br>
❌ Código de status 500 _Internal Server Error_.


print

</details>

<details><summary><h3>Cenário 04 - Verificar exceção ao inserir campo <i>available</i> com tipagem incorreta</h3></summary>

1. Reiniciar aplicação <i>spring boot</i>
2. Cadastrar categoria no <i>endpoint</i> **POST netflix/v1/category** com <i>body</i>:
   * preencher o campo "<i>name</i>" = Drama
   * preencher o campo "<i>available</i>" = "verdadeiro"
   * ```json
     {
         "name": "Drama",
	     "available": "verdadeiro"
     }
     ```

***

**Resultado**

✅ Erro ao criar categoria com campo _message_ informando que não foi possível desserializar o objeto.<br>
✅ Código de status 400 _Bad Request_.


print

</details>

<details><summary><h3>Cenário 05 - Verificar exceção ao não inserir campo <i>available</i><h3></summary>

1. Reiniciar aplicação <i>spring boot</i>
2. Cadastrar categoria no <i>endpoint</i> **POST netflix/v1/category** com <i>body</i>:
   * preencher o campo "<i>name</i>" = Drama
   * ```json
     {
         "name": "Drama"
     }
     ```

***

**Resultado**

✅ Erro ao criar categoria com informações de que o campo _available_ não pode ser nulo.<br>
✅ Código de status 400 _Bad Request_.


print

</details>

<details><summary><h3>Cenário 06 - Verificar exceção ao não inserir campo <i>name</i></h3></summary>

1. Reiniciar aplicação <i>spring boot</i>
2. Cadastrar categoria no <i>endpoint</i> **POST netflix/v1/category** com <i>body</i>:
   * preencher o campo "<i>available</i>" = true
   * ```json
     {
         "available": true
     }
     ```

***

**Resultado**

✅ Erro ao criar categoria com informações de que o campo _name_ não pode ser nulo.<br>
✅ Código de status 400 _Bad Request_.


print

</details>