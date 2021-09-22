# Documentação da Avaliação Simplificada.


### Rotas Web
Nenhuma rota web foi configurada para este projeto

### Rotas API
Rotas sem autenticação
* [POST] - ['/api/user/register'](https://github.com/ramonlima08/teste_simplificado/wiki/userRegister)
* [POST] - '/api/auth/login'

Rotas com autenticação JWT
* [GET] - '/api/user/me'
* [GET] - '/api/painel/permission'
* [GET] - '/api/transaction/history'
* [POST] - '/api/transaction/send'
* [POST] - '/api/transaction/rollback'
* [GET] - '/api/wallet/balance'
* [POST] - '/api/wallet/update'
* [POST] - '/api/notify/send'

### Modelos

* Modelo Entidade Relacionamento (MER)
* Modelo de Fluxo de Dados 