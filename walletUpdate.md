# Usabilidade da rota 'api/wallet/update'

![1](https://img.shields.io/badge/verbo-POST-blue?style=flat-square)

### URL: 
'api/wallet/update'


### Parâmetros
- É necessário enviar o bearer Token no Header

```bash
{
    "amount": "R$ 2.750,25"
}
```

### Validações

- O campo amount é obrigatório
- O campo amount não deve ser negativo

### Retorno JSON

Retorno com mensagem de erro:
```bash
{
    "status": 0,
    "message": "MENSAGEM DE ERRO"
}
```

Retorno sucesso

```bash
{
    "message": "Valor atualizado com sucesso",
    "status": 1,
    "data": {
        "id": 1,
        "name": "João da Silva Bento",
        "email": "joaobento@gmail.com",
        "email_verified_at": null,
        "user_type": 1,
        "cpf_cnpj": 12345678911,
        "created_at": "2021-09-22T01:41:03.000000Z",
        "updated_at": "2021-09-22T01:41:03.000000Z"
    }
}
```

### Descrição

Esta rota serve somente para fins de teste, para poder colocar valor na carteira dos usuários e assim podermos testas as transferências entre os Usuários.


