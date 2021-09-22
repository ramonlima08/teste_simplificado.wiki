# Usabilidade da rota 'api/notify/send'

![1](https://img.shields.io/badge/verbo-POST-blue?style=flat-square)

### URL: 
'api/notify/send'


### Parâmetros
- É necessário enviar o bearer Token no Header

```bash
{
    "transaction_id": "1",
}
```

### Validações

- O campo transaction_id é obrigatório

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
    "status": 1,
    "message": "Notificação enviada com sucesso"
}
```

### Descrição

Esta rota serve para enviar uma notificação para os Usuários envolvidos em uma transação de envio ou estorno.


