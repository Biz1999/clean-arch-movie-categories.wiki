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
      <td>Fluxo alternativo 3b</td>
    </tr>
  </table>

***

### Tabela de Decisão

|**Cenário**|**01**|**02**|
|-----------|------|------|
|**_name_**| Válido | Não preenchido |
|**_available_**| Válido | Não preenchido |
| **Resultado** | Todos as categorias cadastradas retornadas com sucesso no campo <i>data</i>.<br> Código de status de sucesso | Lista vazia retornada com sucesso no campo <i>data</i>.<br> Código de status de sucesso |

***

<details><summary><h3>Cenário 01 - Verificar busca das categorias cadastradas</h3></summary>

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
3. Buscar categoria no <i>endpoint</i> **GET netflix/v1/category**

***

**Resultado**

✅ Categoria cadastrada retornada com sucesso com código de status 200 OK

![](https://github.com/Biz1999/clean-arch-movie-categories/blob/master/docs/v1/test_cases/get_all_categories/get_created_categories.jpg?raw=true)

</details>

<details><summary><h3>Cenário 02 - Verificar busca com nenhuma categoria cadastrada</h3></summary>

1. Reiniciar aplicação <i>spring boot</i>
2. Buscar categorias no <i>endpoint</i> **GET netflix/v1/category**

***

**Resultado**

✅ Lista vazia retornada com sucesso com código de status 200 OK

![](https://github.com/Biz1999/clean-arch-movie-categories/blob/master/docs/v1/test_cases/get_all_categories/get_empty_categories.jpg)
</details>