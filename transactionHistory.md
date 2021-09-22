# Usabilidade da rota 'api/transaction/history'

![1](https://img.shields.io/badge/verbo-GET-green?style=flat-square)

### URL: 
'api/transaction/history'


### Parâmetros
- É necessário enviar o bearer Token no Header
- Não espera parâmetros


### Retorno JSON

Retorno com mensagem de erro:
```bash
{
    "status": 0,
    "message": {
        "email": [
            "Email ja registrado"
        ],
        "cpf_cnpj": [
            "CPF/CNPJ ja registrado"
        ]
    }
}
```

Retorno sucesso

```bash
{
    "user": {
        "id": 1,
        "name": "João da Silva Bento",
        "email": "joaobento@gmail.com",
        "email_verified_at": null,
        "user_type": 1,
        "cpf_cnpj": 12345678911,
        "created_at": "2021-09-22T01:41:03.000000Z",
        "updated_at": "2021-09-22T01:41:03.000000Z"
    },
    "history": [
        {
            "id": 1,
            "transaction_type": 1,
            "user_id_from": 1,
            "user_id_to": 2,
            "date": "2021-09-21 14:21:33",
            "amount": "50.00",
            "status": 0,
            "is_rollback": 0,
            "rollback_transaction_id": 0,
            "created_at": "2021-09-22T02:23:39.000000Z",
            "updated_at": "2021-09-22T02:23:39.000000Z"
        },
        {
            "id": 2,
            "transaction_type": 1,
            "user_id_from": 2,
            "user_id_to": 1,
            "date": "2021-09-21 14:21:33",
            "amount": "150.00",
            "status": 0,
            "is_rollback": 0,
            "rollback_transaction_id": 0,
            "created_at": "2021-09-22T02:24:10.000000Z",
            "updated_at": "2021-09-22T02:24:10.000000Z"
        }
    ]
}
```

### Descrição
Essa rota serve para a view exibir as transações feitas pelo usuário logado ou para o usuário logado
