Microservices Project (Spring Boot & Docker)
Este projeto é uma arquitetura de microsserviços escalável construída com Spring Boot, focada na conteinerização de serviços independentes e orquestração de ambientes com Docker Compose.

O objetivo principal foi aplicar conceitos reais de sistemas distribuídos, como comunicação assíncrona, isolamento de bancos de dados por serviço e deploys simplificados.

🛠️ Tecnologias e Ferramentas
Back-end: Java 17, Spring Boot 3, Spring Cloud (Eureka/API Gateway)

Bancos de Dados: PostgreSQL, MongoDB, Redis (Cache)

Mensageria: Apache Kafka (Arquitetura orientada a eventos)

DevOps: Docker, Docker Compose (Multi-stage builds para otimização de imagens)

🏗️ Arquitetura do Sistema
O ecossistema é dividido nos seguintes microsserviços independentes:

Product Service: Cadastro e gerenciamento de produtos (MongoDB).

Order Service: Processamento de pedidos (PostgreSQL).

Inventory Service: Controle de estoque em tempo real.

Notification Service: Consome eventos do Kafka para disparar alertas/e-mails.

API Gateway: Ponto de entrada único que redireciona as requisições para os serviços corretos através do Eureka Server.
