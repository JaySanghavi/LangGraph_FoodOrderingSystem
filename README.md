# LangGraph Food Ordering System

A **microservice-style backend prototype** for a food ordering platform built using **LangGraph workflows**.
The system processes orders through a workflow pipeline that checks inventory, processes payments, and publishes order events.

This project demonstrates how modern backend services can combine:

* Workflow orchestration
* API-driven architecture
* Event-driven messaging
* Database persistence

---

# Architecture

```
Client (Web / Mobile)
        │
        ▼
     FastAPI
        │
        ▼
    LangGraph
        │
 ┌──────────────┬──────────────┬───────────────┐
 │ Order Node   │ Inventory    │ Payment Node  │
 │              │ Node         │ (Stripe)      │
 └──────────────┴──────────────┴───────────────┘
        │
        ▼
     Kafka Node
        │
        ▼
      MySQL
```

The API receives requests and triggers a LangGraph workflow which processes the order across multiple nodes.

---

# Tech Stack

Backend services and infrastructure used in this project:

* FastAPI — REST API server
* LangGraph — workflow orchestration engine
* SQLAlchemy — database ORM layer
* MySQL — persistent storage
* Apache Kafka — event streaming system
* Stripe — payment processing

---

# Project Structure

```
food_ordering_system/

api_server.py
graph_builder.py
state.py
database.py
models.py
schemas.py

nodes/
    order_node.py
    inventory_node.py
    payment_node.py
    kafka_node.py

services/
    stripe_payment.py
    kafka_producer.py

test.py
README.md
```

---

# Workflow Overview

The LangGraph workflow executes the following steps:

1. **Order Node**

   * Saves the order to the database.

2. **Inventory Node**

   * Verifies stock availability.
   * Updates inventory.

3. **Payment Node**

   * Processes payment using Stripe.

4. **Kafka Node**

   * Publishes an event to Kafka for downstream services such as delivery or analytics.

---

# Installation

## 1. Clone Repository

```
git clone https://github.com/JaySanghavi/LangGraph_FoodOrderingSystem.git
cd langgraph-food-ordering
```

---

## 2. Install Dependencies

```
pip install fastapi uvicorn sqlalchemy pymysql kafka-python stripe langgraph
```

---

# Database Setup

Install and start MySQL.

Create database:

```
CREATE DATABASE food_ordering;
```

Update connection string in `database.py` if necessary.

---

# Kafka Setup

Download Kafka and start services.

Start Zookeeper:

```
bin/zookeeper-server-start.sh config/zookeeper.properties
```

Start Kafka:

```
bin/kafka-server-start.sh config/server.properties
```

Create topic:

```
bin/kafka-topics.sh --create \
--topic food_orders \
--bootstrap-server localhost:9092
```

---

# Stripe Setup

Create a Stripe account and obtain a **test API key**.

Update in:

```
services/stripe_payment.py
```

Example:

```
stripe.api_key = "sk_test_..."
```

---

# Running the API Server

Start the backend service:

```
uvicorn api_server:app --reload
```

Server will start at:

```
http://127.0.0.1:8000
```

Interactive API documentation:

```
http://127.0.0.1:8000/docs
```

---

# API Endpoints

## Create Order

```
POST /orders
```

Request:

```
{
  "order_id": 101,
  "item": "pizza",
  "quantity": 2
}
```

---

## Get Order

```
GET /orders/{order_id}
```

---

## Get Menu

```
GET /menu
```

---

## Update Inventory

```
POST /inventory/update
```

---

## Health Check

```
GET /health
```

---

# Testing the API

You can use the provided test client.

Run:

```
python test.py
```

Example test script:

```
import requests

url = "http://127.0.0.1:8000/orders"

payload = {
    "order_id": 101,
    "item": "pizza",
    "quantity": 2
}

response = requests.post(url, json=payload)

print(response.json())
```

---

# Example Order Flow

```
POST /orders
        │
        ▼
FastAPI Endpoint
        │
        ▼
LangGraph Workflow
        │
        ├── Order stored in DB
        ├── Inventory checked
        ├── Payment processed
        └── Kafka event published
```

---

# Future Improvements

Potential enhancements for production systems:

* Redis caching for menu and inventory
* Kafka consumers for delivery services
* Async FastAPI + Async SQLAlchemy
* Circuit breaker and retry logic
* WebSocket order tracking
* ML-based recommendation engine
* Containerized deployment using Docker

---

# Learning Goals

This project demonstrates:

* Workflow-based backend architecture
* Event-driven microservices
* Integration of payment systems
* API-driven backend development
* LangGraph orchestration patterns

---

# Author

Jay Sanghavi

GitHub: https://github.com/JaySanghavi
