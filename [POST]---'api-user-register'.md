# Usabilidade da rota 'api/user/register'

![1](https://img.shields.io/badge/verbo-POST-blue?style=flat-square)

URL: 'api/user/register'


Parâmetros
```bash
{
    "name": "Ramon Lima",
    "email": "ramonlima08@gmail.com",
    "password": "ramon123456",
    "user_type" : 1,
    "cpf_cnpj" : 12345678911
}
```

o campo user_type faz referencia a uma tabela de tipos de usuários. O Seeder preenche automaticamente:
```bash
[
    '1' => 'Usuário'
    '2' => 'Lojista'
]
```
