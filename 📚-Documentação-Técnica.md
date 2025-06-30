# 🛠️ Documentação Técnica

## 🔐 Autenticação

Autenticação é feita via **JWT**. Após login, o token deve ser incluído no header de todas as requisições protegidas:

```http
Authorization: Bearer <token>
