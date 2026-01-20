# Arquitetura Distribuída para Monitoramento Fisiológico no Modelo Hospital-at-Home

Este projeto implementa uma arquitetura de referência para ingestão, transformação e exposição de dados de sinais vitais utilizando o padrão **HL7 FHIR**.

## Estrutura do Projeto

*   `app/`: Código fonte dos serviços.
    *   `ingestion/`: Produtor Kafka (Simulador de Sensores).
    *   `transformation/`: Worker de processamento (Raw -> FHIR).
    *   `api/`: API RESTful (FastAPI).
*   `docker-compose.yml`: Definição da infraestrutura (Zookeeper, Kafka, TimescaleDB, Kafka UI).
*   `requirements.txt`: Dependências Python.

## Pré-requisitos

1.  **Docker & Docker Compose**: Necessário para rodar a infraestrutura.
2.  **Python 3.12+**: Para rodar os scripts localmente (opcional se rodar tudo via Docker).

## Como Rodar

### 1. Iniciar a Infraestrutura

Certifique-se que o Docker Desktop está rodando.

```bash
docker-compose up -d
```

Acesse o **Kafka UI** em [http://localhost:8080](http://localhost:8080) para monitorar o cluster.

### 2. Configurar Ambiente Python

```bash
pip install -r requirements.txt
```

### 3. Rodar os Serviços

(Instruções futuras para rodar ingestion e api)
