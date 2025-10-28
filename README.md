# 📦 Backend - Digital Twin (Entrega 4)

Este é o backend do projeto **Digital Twin** desenvolvido em Java com Spring Boot. Esta versão implementa autenticação via JWT e exige token para acessar os dados dos sensores.

---

## ✅ Funcionalidades Implementadas

- [x] CRUD de leituras de sensores (`/api/readings`)
- [x] Persistência com banco H2 (modo arquivo)
- [x] Autenticação via endpoint `/auth` com login fixo (`admin` / `1234`)
- [x] Geração de token JWT
- [x] Filtro global para validar token nas requisições protegidas
- [x] CORS configurado para aceitar chamadas do frontend

---

## 🚀 Como executar

### Pré-requisitos

- Java 17+
- Maven
- (Opcional) Docker

### Executar localmente

1. Clone o repositório:
   ```bash
   git clone https://github.com/EnzoAcciari/backend-digitaltwin.git
   ```

2. Acesse a pasta do projeto:
 ```bash
   cd backend-digitaltwin
   ```

3. Execute a aplicação com Maven:
 ```bash
   ./mvnw spring-boot:run
   ```

4. A API estará disponível em:
 ```bash
   http://localhost:8080/api
   ```


## 🛠 Endpoints

### ✅ Autenticação

POST /auth

Corpo:
```json
{
  "username": "admin",
  "password": "1234"
}
```

Retorno:
```json
{
 "token": "JWT_AQUI"
}
```

### 📊 Leituras de Sensores

Necessário enviar o token no header Authorization: Bearer SEU_TOKEN

- GET /api/readings → Listar todas as leituras
- POST /api/readings → Criar nova leitura
- PUT /api/readings/{id} → Atualizar leitura
- DELETE /api/readings/{id} → Remover leitura


## 👥 Integrantes do grupo

- **Enzo Rodrigues Acciari** — RM550262  
- **João Felipe Tebaldi** — RM99333  
- **Júlio Antunes de Lima** — RM551788  
- **Matheus Macedo de Sá** — RM552133

---

## 📝 Banco de dados H2

- Localização do arquivo: ~/sensor-readings.h2.db
- Acesso ao console: http://localhost:8080/h2-console
- JDBC URL: jdbc:h2:file:~/sensor-readings
- Usuário: sa / Senha: (vazio)