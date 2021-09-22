# Usabilidade da rota 'api/wallet/balance'

![1](https://img.shields.io/badge/verbo-GET-green?style=flat-square)

### URL: 
'api/wallet/balance'


### Parâmetros

- É necessário enviar o bearer Token no Header
- Não espera parâmetros

### Retorno JSON

Retorno com mensagem de erro:
```bash
{
    "status": 0,
    "message": "MENSAGEM"
}
```

Retorno sucesso Usuário
```bash
{
    "id": 1,
    "user_id": 1,
    "amount": "2790.57",
    "created_at": "2021-09-22T01:41:03.000000Z",
    "updated_at": "2021-09-22T02:28:06.000000Z"
}
```


### Descrição

Esta rota serve para consultar o saldo do Usuário/Lojista e exibir na tela.