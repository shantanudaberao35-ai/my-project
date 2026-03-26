# Cloud Infrastructure Architecture Overview

This document outlines the cloud infrastructure architecture for our application.

## Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        Web["Web Browser" ]
        Mobile["Mobile App" ]
    end
    
    subgraph "CDN & Security"
        CDN["CDN<br/>CloudFront" ]
        WAF["Web Application<br/>Firewall" ]
    end
    
    subgraph "Load Balancing"
        LB["Application Load Balancer" ]
    end
    
    subgraph "Compute Layer"
        EC2_1["EC2 Instance 1<br/>Auto Scaling Group" ]
        EC2_2["EC2 Instance 2" ]
        EC2_3["EC2 Instance 3" ]
    end
    
    subgraph "Application Services"
        API["API Gateway" ]
        Auth["Authentication<br/>Service" ]
        Process["Processing<br/>Service" ]
    end
    
    subgraph "Data Layer"
        RDS["RDS Database<br/>PostgreSQL" ]
        Cache["ElastiCache<br/>Redis" ]
        S3["S3 Storage<br/>Object Storage" ]
    end
    
    subgraph "Message Queue"
        Queue["SQS/SNS<br/>Message Broker" ]
    end
    
    subgraph "Monitoring & Logging"
        CloudWatch["CloudWatch<br/>Monitoring" ]
        Logs["CloudWatch Logs" ]
    end
    
    subgraph "Backup & Disaster Recovery"
        Backup["Automated Backups" ]
        DR["Disaster Recovery<br/>Region" ]
    end
    
    Web -->|HTTPS| CDN
    Mobile -->|HTTPS| CDN
    CDN --> WAF
    WAF --> LB
    
    LB --> EC2_1
    LB --> EC2_2
    LB --> EC2_3
    
    EC2_1 --> API
    EC2_2 --> API
    EC2_3 --> API
    
    API --> Auth
    API --> Process
    API --> Cache
    
    Auth --> RDS
    Process --> RDS
    Process --> S3
    Process --> Queue
    
    RDS --> Backup
    Backup --> DR
    
    EC2_1 -.->|Metrics| CloudWatch
    EC2_2 -.->|Metrics| CloudWatch
    EC2_3 -.->|Metrics| CloudWatch
    Process -.->|Logs| Logs
    API -.->|Logs| Logs
