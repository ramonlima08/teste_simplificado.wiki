# Usabilidade da rota 'api/transaction/send'

![1](https://img.shields.io/badge/verbo-POST-blue?style=flat-square)

### URL: 
'api/transaction/send'


### Parâmetros
- É necessário enviar o bearer Token no Header

```bash
{
    "transaction_type": "1",
    "user_id_to": "2",
    "date": "2021-09-21 14:21:33",
    "amount" : "R$ 1.530,27"
}
```

### Validações

- Todos os campos são required
- O valor deve ser positivo
- Somente Usuários podem enviar dinheiro
- Usuário não pode enviar dinheiro para si
- Usuário precisa ter saldo para enviar dinheiro
- O sistema consulta um serviço autorizador externo

### Retorno JSON

Retorno com mensagem de erro:
```bash
{
    "status": 0,
    "message": "MENSAGEM DE ERRO"
}
```

Retorno sucesso
- É retornado o ID da transação, para a view requisitar a [notificação por e-mail|sms](https://github.com/ramonlima08/teste_simplificado/wiki/sendNotification)

```bash
{
    "message": "Transferência realizada com sucesso!",
    "status": 1,
    "data": {
        "transaction_id": 6
    }
}
```

### Descrição

Esta rota serve para efetuar transações entre Usuários para Lojistas ou Usuários para outros Usuários


