# Filecoin Onchain Cloud Storage Provider Flow

## Overview
This document illustrates the flow of how storage providers and clients interact in the Filecoin Onchain Cloud decentralized storage system.

## Storage Provider Flow Diagram

```mermaid
flowchart TB
    Start([Start]) --> SP_Init[Storage Provider<br/>Initializes Curio]
    
    SP_Init --> SP_Reg[Register with Onchain<br/>Service Registry]
    
    SP_Reg --> SP_Config[Configure Service:<br/>- Specify warm storage<br/>- Register public key<br/>- Set onchain entity]
    
    SP_Config --> SP_UI[Configure via<br/>Curio Web UI]
    
    SP_UI --> SP_Run[Run Curio with<br/>Public Service]
    
    SP_Run --> SP_Ready{Storage Provider<br/>Ready}
    
    SP_Ready --> Client_Access[Client Accesses<br/>Curio Public API]
    
    Client_Access --> Client_Upload[Client Uploads Data]
    
    Client_Upload --> Client_Sign[Client Signs<br/>Payment Transaction]
    
    Client_Sign --> Curio_Forward[Curio Forwards Transaction<br/>to Warm Storage<br/>Smart Contract]
    
    Curio_Forward --> Storage_Active[Storage Service Active]
    
    Storage_Active --> SP_Settle[Storage Provider<br/>Periodically Settles<br/>Payments]
    
    SP_Settle --> Check_Continue{Continue<br/>Service?}
    
    Check_Continue -->|Yes| Storage_Active
    Check_Continue -->|No| Shutdown[Either Party<br/>Shuts Down Service<br/>and Payments]
    
    Shutdown --> End([End])
    
    style SP_Init fill:#e1f5fe
    style SP_Reg fill:#e1f5fe
    style SP_Config fill:#e1f5fe
    style SP_UI fill:#e1f5fe
    style SP_Run fill:#e1f5fe
    style Client_Upload fill:#fff3e0
    style Client_Sign fill:#fff3e0
    style Client_Access fill:#fff3e0
    style Curio_Forward fill:#f3e5f5
    style Storage_Active fill:#c8e6c9
    style SP_Settle fill:#c8e6c9
    style Shutdown fill:#ffcdd2
```

## Process Steps

### 1. Storage Provider Onboarding
- Storage providers enter the system by running the Curio storage node software
- Initialize Curio and register as storage providers with the onchain service registry
- Specify warm storage service in an onchain message
- Register a public key as their onchain entity
- Configuration is done through the Curio local web UI

### 2. Service Activation
- Storage providers run Curio with the public service enabled
- This opens them up to providing public data storage service

### 3. Client Interaction
- Clients access Curio's public API to request data storage service
- Clients upload their data
- Clients sign a transaction that guarantees payment for the storage service
- Curio forwards this transaction to the warm storage service smart contract

### 4. Payment Settlement
- Storage providers periodically settle payments flowing from user accounts to the storage provider

### 5. Service Termination
- Either client or storage provider can stop engaging in the service
- They can shut down the service and its associated payments