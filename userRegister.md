# Usabilidade da rota 'api/user/register'

![1](https://img.shields.io/badge/verbo-POST-blue?style=flat-square)

### URL: 
'api/user/register'


### Parâmetros

```bash
{
    "name": "João da Silva Bento",
    "email": "joaobento@gmail.com",
    "password": "senha123456",
    "user_type" : 1,
    "cpf_cnpj" : 12345678911
}
```

### Validações

- Todos os campos são required
- Os campos cpf_cnpj e email são únicos.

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
    "message": "Usuário cadastrado com sucesso",
    "status": 1,
    "data": {
        "name": "João Silva",
        "email": "joaosilva@gmail.com",
        "user_type": "1",
        "cpf_cnpj": "10856286799",
        "updated_at": "2021-09-22T05:18:32.000000Z",
        "created_at": "2021-09-22T05:18:32.000000Z",
        "id": 8
    }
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
