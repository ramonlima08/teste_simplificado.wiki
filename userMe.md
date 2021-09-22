# Usabilidade da rota 'api/user/me'

![1](https://img.shields.io/badge/verbo-GET-green?style=flat-square)

### URL: 
'api/user/me'


### Parâmetros

* É necessário enviar o bearer Token no Header
* Não espera parâmetros


### Retorno JSON

Retorno com mensagem de erro:
```bash
{
    "status": 0,
    "message": "MENSAGEM"
}
```

Retorno sucesso

```bash
{
    "id": 1,
    "name": "João da Silva Bento",
    "email": "joaobento@gmail.com",
    "email_verified_at": null,
    "user_type": 1,
    "cpf_cnpj": 12345678911,
    "created_at": "2021-09-22T01:41:03.000000Z",
    "updated_at": "2021-09-22T01:41:03.000000Z"
}
```

### Observações
o campo user_type faz referencia a uma tabela de tipos de usuários. O Seeder preenche automaticamente:
```bash
[
    '1' => 'Usuário'
    '2' => 'Lojista'
]
```
