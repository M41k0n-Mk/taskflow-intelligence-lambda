# TaskFlow Intelligence Lambda 🤖

> **AWS Lambda com Python 3.11** que fornece inteligência artificial simulada para análise de produtividade de times.

## 🎯 Propósito

Recebe eventos de tarefas da API principal via **SQS/RabbitMQ** e retorna insights:

- 📊 **Team Velocity** - Tarefas completadas por dia
- ⚠️ **Risk Detection** - Tarefas em risco de atraso
- 💡 **Recommendations** - Sugestões para melhoria
- 📈 **Predictions** - Estimativa de conclusão

---

## 📋 Stack

| Componente | Tecnologia |
|-----------|-----------|
| **Runtime** | Python 3.11 |
| **Infrastructure** | AWS Lambda |
| **Messaging** | SQS/RabbitMQ |
| **Framework** | Boto3 (AWS SDK) |
| **Validation** | Pydantic |
| **IaC** | SAM (Serverless Application Model) |

---

## 🏗️ Estrutura

```
taskflow-intelligence-lambda/
├── src/
│   ├── handlers.py           # Main Lambda handlers
│   ├── services/
│   │   ├── analytics.py      # Analytics calculations
│   │   ├── predictions.py    # Risk predictions
│   │   └── recommendations.py # AI recommendations
│   ├── models/
│   │   ├── task.py
│   │   ├── event.py
│   │   └── response.py
│   └── utils/
│       ├── logger.py
│       └── validators.py
├── tests/
├── template.yaml             # SAM CloudFormation template
├── requirements.txt
└── README.md
```

---

## 🚀 Quick Start

### Pré-requisitos
- Python 3.11+
- AWS SAM CLI
- Docker (para testes locais)
- AWS Account (para deployment)

### Setup Local

```bash
# 1. Clone
git clone https://github.com/M41k0n-Mk/taskflow-intelligence-lambda.git
cd taskflow-intelligence-lambda

# 2. Crie virtualenv
python3 -m venv venv
source venv/bin/activate

# 3. Instale dependências
pip install -r requirements.txt

# 4. Teste localmente com SAM
sam build
sam local start-api

# 5. Envie um evento de teste
curl -X POST http://localhost:3000/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "taskId": 123,
    "teamId": "design-team",
    "event": "TASK_COMPLETED",
    "duration": 3
  }'
```

---

## 📡 Eventos Suportados

### 1. Task Created
```json
{
  "taskId": 123,
  "title": "Criar wireframes",
  "teamId": "design-team",
  "event": "TASK_CREATED",
  "priority": "HIGH",
  "createdAt": "2025-01-10T10:00:00Z"
}
```

### 2. Task Completed
```json
{
  "taskId": 123,
  "teamId": "design-team",
  "event": "TASK_COMPLETED",
  "duration": 3,
  "priority": "HIGH"
}
```

### 3. Task Assigned
```json
{
  "taskId": 123,
  "teamId": "design-team",
  "event": "TASK_ASSIGNED",
  "assignedTo": "designer@email.com"
}
```

---

## 🔮 IA Simulation Logic

### Team Velocity
```python
def calculate_team_velocity(tasks, period=7):
    """
    Calcula tarefas completadas por dia na última semana
    
    Exemplo: 4.2 tarefas/dia significa 29 tarefas em 7 dias
    """
    completed = [t for t in tasks if t.status == "DONE"]
    return len(completed) / period
```

### Risk Detection
```python
def identify_at_risk_tasks(tasks):
    """
    Identifica tarefas em risco:
    - Sem progresso por 5+ dias
    - Deadline próximo + IN_PROGRESS
    - Bloqueadas por mais de 2 dias
    """
    risk_tasks = []
    for task in tasks:
        if is_at_risk(task):
            risk_tasks.append({
                "taskId": task.id,
                "riskLevel": "HIGH" | "MEDIUM" | "LOW",
                "reason": "..."
            })
    return risk_tasks
```

### Recommendations
```python
# Exemplo de recomendação
{
  "recommendation": "Aumentar resources para tasks com prioridade HIGH",
  "confidence": 0.85,
  "reason": "70% das tasks HIGH priority estão atrasadas"
}
```

---

## 📤 Response Example

```json
{
  "statusCode": 200,
  "body": {
    "teamId": "design-team",
    "timestamp": "2025-01-10T14:30:00Z",
    "metrics": {
      "velocity": 4.2,
      "averageCompletionTime": "3.5 days",
      "estimatedCompletion": "2025-01-15"
    },
    "atRiskTasks": [
      {
        "taskId": 123,
        "title": "Criar wireframes",
        "riskLevel": "MEDIUM",
        "reason": "Designer em férias até 12/01"
      }
    ],
    "insights": [
      "Team Design está 15% mais rápido que a média",
      "2 tarefas bloqueadas há 3+ dias - revise workflow",
      "Priorize tasks com status BLOCKED"
    ],
    "recommendations": [
      {
        "action": "Reparametrizar recursos",
        "priority": "HIGH",
        "impact": "Pode reduzir atraso em 20%"
      }
    ]
  }
}
```

---

## 🚢 Deployment

### Deploy na AWS
```bash
# 1. Build
sam build

# 2. Deploy (primeira vez com guided)
sam deploy --guided

# 3. Deploy subsequentes
sam deploy
```

### Environment Variables
```yaml
# template.yaml
Environment:
  Variables:
    RABBITMQ_URL: ${RABBITMQ_URL}
    API_URL: ${API_URL}
    LOG_LEVEL: INFO
```

---

## 🧪 Testes

```bash
# Unit tests
pytest tests/

# Com coverage
pytest --cov=src tests/

# Integration tests
pytest tests/integration/
```

---

## 📊 Monitoramento

CloudWatch Metrics:
- `TasksAnalyzed` - Total de tarefas analisadas
- `InsightsGenerated` - Insights gerados
- `AverageExecutionTime` - Tempo médio de execução
- `ErrorRate` - Taxa de erro

---

## 🔗 Integração

### com RabbitMQ
```python
import pika

def listen_to_events():
    connection = pika.BlockingConnection(pika.ConnectionParameters('localhost'))
    channel = connection.channel()
    
    channel.queue_declare(queue='analytics.queue', durable=True)
    channel.basic_consume(queue='analytics.queue', on_message_callback=process_event)
    
    channel.start_consuming()
```

### com SQS
```python
import boto3

def get_sqs_messages():
    sqs = boto3.client('sqs')
    response = sqs.receive_message(
        QueueUrl=os.environ['ANALYTICS_QUEUE_URL'],
        MaxNumberOfMessages=10
    )
    return response.get('Messages', [])
```

---

## 🤝 Contributing

Veja [CONTRIBUTING.md](../CONTRIBUTING.md) na raiz do projeto.

---

## 📝 Roadmap

- [ ] Integração com OpenAI/Anthropic para IA real
- [ ] Cache de resultados com Redis
- [ ] Dashboard de analytics em tempo real
- [ ] Exportação de insights para BI tools

---

## 👨‍💻 Autor

**GitHub**: [@M41k0n-Mk](https://github.com/M41k0n-Mk)

---

**⭐ Se achou útil, deixe uma estrela!**

## 🔗 Integração com TaskFlow API

1. **Evento**: Tarefa criada na API
2. **Fila**: RabbitMQ publica em exchange
3. **Bridge**: SQS recebe do RabbitMQ
4. **Lambda**: Processa e analisa
5. **Webhook**: Retorna insights para API
6. **Armazenamento**: Redis cache na API

## 🧪 Testes

```bash
# Testes unitários
pytest tests/unit/

# Testes de integração
pytest tests/integration/

# Coverage
pytest --cov=src/ tests/
```

## 🌳 Eventos Suportados

```json
{
  "eventType": "TASK_CREATED",
  "teamId": "design-team",
  "taskId": 123,
  "title": "Criar wireframes",
  "priority": "HIGH",
  "assignedTo": "designer@company.com",
  "createdAt": "2025-12-17T09:15:00Z"
}
```

## 📊 Output da Análise

```json
{
  "teamVelocity": 4.2,
  "estimatedCompletion": "2025-12-19",
  "atRiskTasks": [...],
  "insights": [...],
  "confidence": 0.85
}
```

## 📈 Roadmap

- **Fase 1**: Setup SAM, basic handlers
- **Fase 2**: Analytics engine
- **Fase 3**: IA simulada
- **Fase 4**: Integração com API
- **Fase 5**: Deployment AWS

## 🤝 Como Contribuir

Este projeto é um portfolio técnico. Sinta-se livre para fork e adaptar!

## 📝 Licença

MIT License - veja LICENSE para detalhes

---

**Criado com ❤️ para demonstrar arquitetura serverless e processamento de eventos**

