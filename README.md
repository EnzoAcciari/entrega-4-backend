# Desafio Digital Twin – Entrega 3 - Backend Java + Spring Boot

## 👥 Integrantes do Grupo
- **Enzo Rodrigues Acciari** — RM550262  
- **João Felipe Tebaldi** — RM99333  
- **Júlio Antunes de Lima** — RM551788  
- **Matheus Macedo de Sá** — RM552133  

---

## 🧾 Descrição

Backend RESTful desenvolvido em **Spring Boot** com persistência de dados em banco **H2 (modo arquivo)**.  
Este backend é responsável por armazenar e fornecer leituras de sensores e está totalmente integrado ao app **React Native** do frontend.

---

## ⚙️ Tecnologias Utilizadas

- Java 17+
- Spring Boot
- Spring Web
- Spring Data JPA
- H2 Database (modo file)
- CORS habilitado

---

## 🚀 Como Executar o Backend

### 1. Pré-requisitos
- Java 17 ou superior
- Maven instalado

### 2. Rodar o projeto
```bash
./mvnw spring-boot:run
```

O backend estará disponível em:  
📡 `http://localhost:8080`

---

## 💾 Banco de Dados

- Tipo: **H2 (modo arquivo)**
- Localização:  
  `./data/readings.mv.db`

---

## 🔌 Endpoints Disponíveis

### ✅ Criar nova leitura
**POST** `/api/readings`

**Exemplo JSON:**
```json
{
  "sensorId": "sensor-01",
  "readingValue": 25.7,
  "timestamp": "2025-09-25T14:00:00"
}
```

---

### 📥 Listar todas as leituras
**GET** `/api/readings`

---

### 📥 Listar por sensor específico
**GET** `/api/readings/{sensorId}`

---

## 🔄 Testes com `curl`

### Criar leitura
```bash
curl -X POST http://localhost:8080/api/readings \
-H "Content-Type: application/json" \
-d "{\"sensorId\":\"sensor-01\",\"readingValue\":25.7,\"timestamp\":\"2025-09-25T14:00:00\"}"
```

### Buscar todas
```bash
curl http://localhost:8080/api/readings
```

### Buscar por sensor
```bash
curl http://localhost:8080/api/readings/sensor-01
```

---

## 🔐 CORS

O backend possui **CORS habilitado** para que o app frontend React Native possa consumir a API mesmo hospedado em outra origem.

---

## 🔗 Integração com Frontend

Para integrar o backend com o app mobile:

1. Certifique-se de que o backend esteja rodando em `http://localhost:8080` (ou a URL configurada).
2. No app frontend, acesse a tela **Configurações** e informe a URL da API, por exemplo:
   ```
   http://10.0.2.2:8080/api  # Emulador Android
   http://localhost:8080/api  # Rodando em navegador
   ```

---

## 📝 Observações

- Banco de dados persiste entre execuções no modo file.
- CORS configurado via `@CrossOrigin` no controller.
- O backend pode ser acessado pelo frontend após definir a URL correta.

---