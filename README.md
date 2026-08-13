# Sistema de Monitoramento e Controle de Motores e Esteiras Transportadoras

> Projeto acadêmico — Grupo 8

## 📋 Sobre o Projeto

Este projeto consiste em uma aplicação de console desenvolvida em **Dart** para o monitoramento industrial e controle de dispositivos IoT (**ESP32**). O sistema utiliza o **Firebase Realtime Database** para o armazenamento dos dados em tempo real (temperatura e velocidade) e envio de comandos remotos.

Para garantir a integridade e o histórico dos dados corporativos (empresas, setores, esteiras, etc.), foi implementada uma camada de persistência em **MySQL**. Essa estrutura relacional alimenta, por fim, dashboards estratégicos de Business Intelligence no **Power BI**, permitindo a análise de tendências e tomadas de decisão baseadas em dados.

## 🏗️ Arquitetura do Sistema

```
┌─────────────┐      ┌──────────────────────────┐      ┌───────────┐
│  Arduino    │ ───► │  Firebase Realtime        │ ───► │  Console  │
│  ESP32      │      │  Database (tempo real)    │      │  (Dart)   │
└─────────────┘      └──────────────────────────┘      └─────┬─────┘
   ▲ sensores               ▲ comandos remotos                 │
   │ temperatura/velocidade │                                  ▼
   │                        │                          ┌───────────────┐
   └────────────────────────┘                          │  MySQL         │
                                                         │  (histórico)   │
                                                         └───────┬────────┘
                                                                 ▼
                                                         ┌───────────────┐
                                                         │  Power BI      │
                                                         │  (dashboards)  │
                                                         └───────────────┘
```

O ESP32 coleta os dados dos sensores e os envia ao Firebase em tempo real. A aplicação em Dart consome esses dados, exibe o status atual e permite o envio de comandos remotos ao dispositivo. Em paralelo, os dados corporativos e o histórico das operações são persistidos em MySQL, servindo de fonte para os dashboards de BI no Power BI.

## 🚀 Funcionalidades

- Monitoramento em tempo real de temperatura e velocidade das esteiras via Firebase.
- Envio de comandos remotos para o ESP32 (controle de motores e esteiras).
- Cadastro e organização de dados corporativos (empresas, setores, esteiras) em MySQL.
- Manutenção de histórico das operações para consulta e auditoria.
- Dashboards de BI no Power BI para análise de tendências e apoio à tomada de decisão.

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Aplicação de console | Dart |
| Banco de dados relacional | MySQL |
| Banco de dados NoSQL / tempo real | Firebase Realtime Database |
| Hardware / IoT | Arduino ESP32 |
| Business Intelligence | Microsoft Power BI |

## 📦 Estrutura do Projeto

```
├── firmware/          # Código do ESP32 (sensores e comunicação com Firebase)
├── console_app/       # Aplicação Dart (monitoramento e envio de comandos)
├── database/          # Scripts SQL (schema e seeds do MySQL)
└── powerbi/           # Arquivo(s) .pbix e queries de conexão
```

## ⚙️ Como Executar

1. Configure o firmware do ESP32 com as credenciais de Wi-Fi e do Firebase.
2. Configure a conexão com o banco MySQL na aplicação Dart.
3. Execute a aplicação de console para iniciar o monitoramento:
   ```bash
   dart run console_app/bin/main.dart
   ```
4. Conecte o Power BI ao MySQL para visualizar os dashboards.

## 👥 Equipe

- Beatriz de Cassia Bettio
- Eduardo Mangueira de Castro Moraes
- Ester de Lima Machado
- Gabriel Ricardo da Cunha
- João Pedro de Souza Serafim
- Sandy de Souza Lima
