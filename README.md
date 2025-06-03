# Entrega 2 - Sprint2 - Backend em Java com Spring Boot e H2

## 👨‍💻 Informações dos Integrantes
- Nome: Enzo Rodrigues Acciari  
  RM: 550262
- Nome: João Felipe Tebaldi 
  RM: 99333  
- Nome: Júlio Antunes de Lima   
  RM: 551788
- Nome: Matheus Macedo de Sá
  RM: 552133

## 🧾 Descrição
Backend RESTful para leitura de sensores, com persistência em banco de dados H2 (modo file). Fornece endpoints para criar e consultar leituras, que podem ser consumidos pelo app frontend.

---

## 🚀 Como executar

### Pré-requisitos:
- Java 17+
- Maven

---

### Comando para rodar:
```bash
./mvnw spring-boot:run

```

---

### 📁 Estrutura do Banco de Dados:
Banco: H2 (modo arquivo)

Localização do arquivo:
```bash
./data/readings.mv.db

```

---

### 🔌 Endpoints disponíveis:

### Criar nova leitura:
**POST** `/api/readings`

**Exemplo de requisição:**
```json
{
  "sensorId": "sensor-01",
  "readingValue": 25.7,
  "timestamp": "2025-06-02T18:45:00"
}

```
---

### Listar todas as leituras:
**GET** `/api/readings`

### Listar leituras por sensorId:
**GET** `/api/readings/{sensorId}`

---

### 🧪 Testes com curl:

#### POST
```bash
curl -X POST http://localhost:8080/api/readings \
-H "Content-Type: application/json" \
-d "{\"sensorId\":\"sensor-01\",\"readingValue\":25.7,\"timestamp\":\"2025-06-02T18:45:00\"}"
```

#### GET todas
```bash
curl http://localhost:8080/api/readings
```

#### GET por sensorId
```bash
curl http://localhost:8080/api/readings/sensor-01
```

---

### 🌐 CORS
O CORS está liberado para consumo pelo frontend.



