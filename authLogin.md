# Usabilidade da rota 'api/auth/login'

![1](https://img.shields.io/badge/verbo-POST-blue?style=flat-square)

### URL: 
'api/auth/login'


### Parâmetros

```bash
{
    "email": "joaobento@gmail.com",
    "password": "senha123456",
}
```

### Validações

- Verifica usuário e senha para efetuar o login

### Retorno JSON

Retorno com mensagem de erro:
```bash
{
    "status": 0,
    "error": "Unauthorized"
}
```

Retorno sucesso

```bash
{
    "access_token": "TOKEN_HASH",
    "token_type": "bearer",
    "expires_in": 3600
}
```

### Observações
O access_token deve ser memorizado para ser enviado nas requisições protegidas.