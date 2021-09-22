# Usabilidade da rota 'api/painel/permission'

![1](https://img.shields.io/badge/verbo-GET-green?style=flat-square)

### URL: 
'api/painel/permission'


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
    "1": "Consultar Saldo",
    "2": "Histórico de Transações",
    "3": "Enviar Dinheiro"
}
```

Retorno sucesso Lojista
```bash
{
    "1": "Consultar Saldo",
    "2": "Histórico de Transações"
}
```

### Descrição

Esta rota serve para a view poder limitar as ações que cada usuário terá no aplicativo.