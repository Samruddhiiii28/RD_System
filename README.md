# 💳 FinTech – Digital Recurring Deposit (RD) System

A full-stack FinTech application designed to simplify recurring deposit management, track installments and transactions, and provide intelligent customer support through an AI-powered chatbot.

## 📌 Project Overview

The Digital Recurring Deposit System is a web-based banking application that enables users to manage recurring deposit accounts digitally.

The platform aims to provide secure authentication, RD account management, installment tracking, transaction history, and AI-powered customer assistance.

The application combines modern backend technologies with an interactive frontend to provide a convenient digital banking experience.

## 🎯 Objectives

- Develop a secure digital recurring deposit management platform.
- Simplify RD account creation and installment tracking.
- Maintain transaction history and customer records.
- Implement JWT-based authentication.
- Integrate an AI-powered customer support chatbot.
- Provide conversation history and chatbot analytics.
- Deploy the application using Docker and AWS EC2.

## ✨ Key Features

### 1. Digital Recurring Deposit Management
- Customer registration and login.
- Recurring deposit account management.
- Monthly installment tracking.
- Transaction history management.
- Secure customer authentication.

### 2. AI-Powered Customer Support Chatbot
- Automated responses to customer queries.
- Intelligent customer assistance.
- Conversation history tracking.
- Chatbot analytics dashboard.
- Chatbot training and knowledge management.

### 3. Security
- JWT-based authentication.
- Secure API communication.
- Role-based access control (where implemented).
- Database-backed customer information.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Backend programming |
| Spring Boot | Backend application development |
| Spring Data JPA | Database operations |
| Hibernate | ORM |
| React.js | Frontend development |
| PostgreSQL | Relational database |
| REST APIs | Frontend-backend communication |
| JWT | Authentication |
| Docker | Application containerization |
| AWS EC2 | Cloud deployment |
| Gradle | Build automation |
| Swagger / OpenAPI | API documentation |

## 🏗️ System Architecture

```text
             CUSTOMER
                 |
                 v
          REACT.JS FRONTEND
                 |
                 v
             REST APIs
                 |
                 v
          SPRING BOOT BACKEND
                 |
       +---------+----------+
       |         |          |
       v         v          v
   RD SERVICE  SECURITY  CHATBOT SERVICE
       |        (JWT)         |
       v                      v
   JPA / HIBERNATE       AI INTEGRATION
       |
       v
   POSTGRESQL DATABASE

       DOCKER
          |
          v
       AWS EC2
