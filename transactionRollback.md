# Usabilidade da rota 'api/transaction/rollback'

![1](https://img.shields.io/badge/verbo-POST-blue?style=flat-square)

### URL: 
'api/transaction/rollback'


### Parâmetros
- É necessário enviar o bearer Token no Header

```bash
{
    "transaction_id": "1",
}
```

### Validações

- O campo transaction_id é obrigatório
- Lojista não pode executar estorno
- A transação precisa ter sido completada para estornar
- A transação não pode já ter sido estornado

### Retorno JSON

Retorno com mensagem de erro:
```bash
{
    "status": 0,
    "message": "MENSAGEM DE ERRO"
}
```

Retorno sucesso
- É retornado o ID da transação, para a view requisitar a [notificação por e-mail|sms](https://github.com/ramonlima08/teste_simplificado/wiki/notifySend)

```bash
{
    "message": "Transferência estornada com sucesso!",
    "status": 1,
    "data": {
        "transaction_id": 9
    }
}
```

### Descrição

Esta rota serve para estornar uma transação, quando um estorno é executado fica registrado no sistema qual transação foi estornada, e é gerado um novo registro de transferência de valores, já que o valor retornou para a conta de origem.


