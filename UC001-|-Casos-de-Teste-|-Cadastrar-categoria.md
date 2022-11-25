### Tabela de Cenários
<table>
    <tr>
      <td><b>Cenário 01</b></td>
      <td>Fluxo principal</td>
      <td></td>
    </tr>
    <tr>
      <td><b>Cenário 02</b></td>
      <td>Fluxo principal</td>
      <td>Fluxo alternativo 2b</td>
    </tr>
    <tr>
      <td><b>Cenário 03</b></td>
      <td>Fluxo principal</td>
      <td>Fluxo principal</td>
    </tr>
    <tr>
      <td><b>Cenário 04</b></td>
      <td>Fluxo principal</td>
      <td>Fluxo de exceção 2c</td>
    </tr>
    <tr>
      <td><b>Cenário 05</b></td>
      <td>Fluxo principal</td>
      <td>Fluxo de exceção 2d</td>
    </tr>
    <tr>
      <td><b>Cenário 06</b></td>
      <td>Fluxo principal</td>
      <td>Fluxo de exceção 2e</td>
    </tr>
  </table>

***

### Tabela de Decisão
<table class="tg">
<thead>
  <tr>
    <th class="tg-xxp7">Tipo</th>
    <th class="tg-xxp7">Campo</th>
    <th class="tg-xxp7">Valores Aceitos</th>
    <th class="tg-xxp7">Valores não aceitos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-wa1i" rowspan="5">Entrada</td>
    <td class="tg-nrix" rowspan="3">name</td>
    <td class="tg-nrix">valor&nbsp;&nbsp;&nbsp;String</td>
    <td class="tg-nrix">valor&nbsp;&nbsp;&nbsp;null</td>
  </tr>
  <tr>
    <td class="tg-nrix">Não existente no banco de dados</td>
    <td class="tg-nrix">Existente&nbsp;&nbsp;&nbsp;no banco de dados</td>
  </tr>
  <tr>
    <td class="tg-nrix">Vazio</td>
    <td class="tg-nrix"></td>
  </tr>
  <tr>
    <td class="tg-nrix" rowspan="2">available</td>
    <td class="tg-nrix">Valores&nbsp;&nbsp;&nbsp;Booleanos, String "true" / "false", ou inteiro</td>
    <td class="tg-nrix">Valores&nbsp;&nbsp;&nbsp;não booleanos, String diferente "true" / "false" ou não&nbsp;&nbsp;&nbsp;inteiro</td>
  </tr>
  <tr>
    <td class="tg-nrix">Não existente no banco de dados</td>
    <td class="tg-nrix">Existente&nbsp;&nbsp;&nbsp;no banco de dados</td>
  </tr>
  <tr>
    <td class="tg-wa1i" rowspan="4">Saída</td>
    <td class="tg-nrix">status</td>
    <td class="tg-nrix">String&nbsp;&nbsp;&nbsp;e diferente de vazio</td>
    <td class="tg-nrix"></td>
  </tr>
  <tr>
    <td class="tg-nrix">code</td>
    <td class="tg-nrix">String&nbsp;&nbsp;&nbsp;e diferente de vazio</td>
    <td class="tg-nrix"></td>
  </tr>
  <tr>
    <td class="tg-nrix">message</td>
    <td class="tg-nrix">String&nbsp;&nbsp;&nbsp;e diferente de vazio</td>
    <td class="tg-nrix"></td>
  </tr>
  <tr>
    <td class="tg-nrix">data</td>
    <td class="tg-nrix">Lista</td>
    <td class="tg-nrix"></td>
  </tr>
</tbody>
</table>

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

![](https://github.com/Biz1999/clean-arch-movie-categories/blob/master/docs/v1/test_cases/create_category/1/category_created.jpg)

✅ Categoria retornada com sucesso com código de status 200 OK

![](https://github.com/Biz1999/clean-arch-movie-categories/blob/master/docs/v1/test_cases/create_category/1/get_categories.jpg)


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

![](https://github.com/Biz1999/clean-arch-movie-categories/blob/master/docs/v1/test_cases/create_category/2/category_recreated.jpg)


✅ Categoria não cadastrada novamente, pois não houve mudança no campo _available_

![](https://github.com/Biz1999/clean-arch-movie-categories/blob/master/docs/v1/test_cases/create_category/2/get_categories.jpg)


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


![](https://github.com/Biz1999/clean-arch-movie-categories/blob/master/docs/v1/test_cases/create_category/3/create_error.jpg)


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

![](https://github.com/Biz1999/clean-arch-movie-categories/blob/master/docs/v1/test_cases/create_category/4/error_create_category.jpg)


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


![](https://github.com/Biz1999/clean-arch-movie-categories/blob/master/docs/v1/test_cases/create_category/5/create_category_error.jpg)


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

![](https://github.com/Biz1999/clean-arch-movie-categories/blob/master/docs/v1/test_cases/create_category/6/create_category_error.jpg)


</details>