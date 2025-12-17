# TaskFlow Intelligence Lambda

[![Status](https://img.shields.io/badge/status-development-yellow)]()
[![Python](https://img.shields.io/badge/python-3.11+-blue)]()
[![License](https://img.shields.io/badge/license-MIT-blue)]()

**Serviço AWS Lambda (Python) para análise de inteligência artificial e processamento de eventos da TaskFlow API.**

## 🎯 Objetivo

Demonstrar capacidades em:
- ✅ Serverless Architecture com AWS Lambda
- ✅ Integração de filas (RabbitMQ → SQS bridge)
- ✅ Python moderno com type hints
- ✅ Processamento de eventos assíncrono
- ✅ IA simulada para análise de produtividade

## 🏗️ Stack Técnico

| Componente | Tecnologia |
|-----------|-----------|
| Runtime | Python 3.11+ |
| Serverless | AWS Lambda |
| Queues | AWS SQS (bridge do RabbitMQ) |
| Infrastructure as Code | AWS SAM |
| Package Manager | pip + requirements.txt |
| Testing | pytest + moto |
| Deployment | GitHub Actions |

## 🚀 Quick Start

### Pré-requisitos
- Python 3.11+
- AWS SAM CLI
- AWS Credentials configuradas
- Docker (para testes locais)

### Setup Local

```bash
# Clone o repositório
git clone https://github.com/M41k0n-Mk/taskflow-intelligence-lambda.git
cd taskflow-intelligence-lambda

# Instale dependências
pip install -r requirements.txt

# Execute os testes
pytest tests/

# Inicie o Lambda localmente
sam local start-api

# Deploy para AWS
sam deploy --guided
```

## 📋 Funcionalidades

### Processamento de Eventos
- ✅ Recebe eventos do SQS (bridged do RabbitMQ)
- ✅ Processa histórico de tarefas
- ✅ Calcula métricas de produtividade

### Análise de Inteligência Artificial (Simulada)
- ✅ Calcula velocity do time (tarefas/dia)
- ✅ Identifica tarefas em risco
- ✅ Gera insights automáticos
- ✅ Recomenda alocação de recursos

### Integração
- ✅ Webhook para retornar resultados à API
- ✅ Dead letter queue para falhas
- ✅ Structured logging
- ✅ CloudWatch metrics

## 📁 Estrutura do Projeto

```
taskflow-intelligence-lambda/
├── src/
│   ├── handlers/
│   │   ├── task_analysis.py       # Main handler
│   │   └── health_check.py        # Health check
│   ├── services/
│   │   ├── analytics_service.py   # Lógica de analytics
│   │   └── ai_service.py          # IA simulada
│   ├── models/
│   │   └── analytics_model.py     # Data models
│   └── utils/
│       ├── logger.py
│       └── validators.py
├── tests/
│   ├── unit/
│   └── integration/
├── template.yaml                  # SAM template
├── requirements.txt
├── pytest.ini
└── README.md
```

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

