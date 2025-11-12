# Testes Postman - API de Autenticação uHunter

## 📋 Como Importar a Collection

1. Abra o Postman
2. Clique em **Import** (canto superior esquerdo)
3. Selecione o arquivo `postman_collection.json`
4. A collection "uHunter - Auth API" será importada

## 🔧 Configuração Inicial

### Variáveis de Ambiente

A collection já vem com variáveis pré-configuradas:
- `base_url`: `http://localhost:8080` (ajuste se necessário)
- `auth_token`: Será preenchido automaticamente após login/registro
- `user_id`, `user_email`, `user_name`, `user_role`: Preenchidos automaticamente

## 🧪 Testes Disponíveis

### 1. Health Check
**GET** `/api/auth/health`

Verifica se o serviço está rodando.

**Resposta esperada:**
```
Status: 200 OK
Body: "Auth service is running"
```

---

### 2. Register - Novo Usuário ✅
**POST** `/api/auth/register`

**Body:**
```json
{
    "name": "João Silva",
    "email": "joao.silva@example.com",
    "password": "senha123"
}
```

**Resposta esperada:**
```
Status: 201 Created
Body: {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "type": "Bearer",
    "id": 1,
    "email": "joao.silva@example.com",
    "name": "João Silva",
    "role": "CLIENT"
}
```

**Nota:** O token será salvo automaticamente na variável `auth_token`.

---

### 3. Register - Email Duplicado ❌
**POST** `/api/auth/register`

**Body:**
```json
{
    "name": "Maria Santos",
    "email": "joao.silva@example.com",
    "password": "outrasenha456"
}
```

**Resposta esperada:**
```
Status: 400 Bad Request
```

---

### 4. Register - Validação (Email Inválido) ❌
**POST** `/api/auth/register`

**Body:**
```json
{
    "name": "Pedro Costa",
    "email": "email-invalido",
    "password": "senha123"
}
```

**Resposta esperada:**
```
Status: 400 Bad Request
Body: (erro de validação)
```

---

### 5. Register - Validação (Senha Curta) ❌
**POST** `/api/auth/register`

**Body:**
```json
{
    "name": "Ana Lima",
    "email": "ana.lima@example.com",
    "password": "123"
}
```

**Resposta esperada:**
```
Status: 400 Bad Request
Body: (erro de validação - senha deve ter no mínimo 6 caracteres)
```

---

### 6. Login - Sucesso ✅
**POST** `/api/auth/login`

**Body:**
```json
{
    "email": "joao.silva@example.com",
    "password": "senha123"
}
```

**Resposta esperada:**
```
Status: 200 OK
Body: {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "type": "Bearer",
    "id": 1,
    "email": "joao.silva@example.com",
    "name": "João Silva",
    "role": "CLIENT"
}
```

**Nota:** O token será salvo automaticamente na variável `auth_token`.

---

### 7. Login - Credenciais Inválidas ❌
**POST** `/api/auth/login`

**Body:**
```json
{
    "email": "joao.silva@example.com",
    "password": "senha_errada"
}
```

**Resposta esperada:**
```
Status: 401 Unauthorized
```

---

### 8. Login - Usuário Não Existe ❌
**POST** `/api/auth/login`

**Body:**
```json
{
    "email": "naoexiste@example.com",
    "password": "senha123"
}
```

**Resposta esperada:**
```
Status: 401 Unauthorized
```

---

### 9. Login - Validação (Email Vazio) ❌
**POST** `/api/auth/login`

**Body:**
```json
{
    "email": "",
    "password": "senha123"
}
```

**Resposta esperada:**
```
Status: 400 Bad Request
Body: (erro de validação)
```

---

## 🔐 Testando Endpoints Protegidos

Para testar se o JWT está funcionando, você pode criar um endpoint de teste ou usar qualquer endpoint protegido.

### Exemplo de Requisição com Token

**Headers:**
```
Authorization: Bearer {{auth_token}}
```

O token será automaticamente preenchido pela variável `auth_token` que foi salva após o login/registro.

---

## 📝 Sequência Recomendada de Testes

1. **Health Check** - Verificar se o serviço está rodando
2. **Register - Novo Usuário** - Criar um usuário de teste
3. **Login - Sucesso** - Fazer login com o usuário criado
4. **Register - Email Duplicado** - Testar validação de email único
5. **Login - Credenciais Inválidas** - Testar segurança
6. **Teste - Endpoint Protegido (Com Token)** - Verificar se o JWT funciona

---

## 🚀 Iniciando o Servidor

Antes de testar, certifique-se de que o servidor Spring Boot está rodando:

```bash
./mvnw spring-boot:run
```

Ou se estiver usando Maven instalado:

```bash
mvn spring-boot:run
```

O servidor estará disponível em: `http://localhost:8080`

---

## 💡 Dicas

1. **Ordem dos Testes:** Execute primeiro o registro, depois o login. O token será salvo automaticamente.

2. **Variáveis Automáticas:** Após login/registro bem-sucedido, as variáveis `auth_token`, `user_id`, `user_email`, etc. são preenchidas automaticamente.

3. **Token Expiração:** Por padrão, os tokens expiram em 24 horas. Se receber erro 401, faça login novamente.

4. **H2 Console:** Você pode acessar o console do H2 em `http://localhost:8080/h2-console` para ver os dados salvos:
   - JDBC URL: `jdbc:h2:mem:testdb`
   - Username: `sa`
   - Password: (vazio)

---

## 🔍 Verificando os Dados no Banco

Após criar usuários, você pode verificar no H2 Console:

```sql
SELECT * FROM users;
```

Isso mostrará todos os usuários cadastrados (a senha estará criptografada).

