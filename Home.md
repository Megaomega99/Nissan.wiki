<html>
<body>
<!--StartFragment--><html><head></head><body><h1>EV Battery Health Predictor - Technical Wiki</h1>
<h2>📋 Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#system-architecture-overview">System Architecture Overview</a></li>
<li><a href="https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#database-design-and-data-modeling">Database Design and Data Modeling</a></li>
<li><a href="https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#machine-learning-engine">Machine Learning Engine</a></li>
<li><a href="https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#api-design-and-microservices">API Design and Microservices</a></li>
<li><a href="https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#data-processing-pipeline">Data Processing Pipeline</a></li>
<li><a href="https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#frontend-architecture">Frontend Architecture</a></li>
<li><a href="https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#security-and-authentication">Security and Authentication</a></li>
<li><a href="https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#deployment-and-devops">Deployment and DevOps</a></li>
<li><a href="https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#performance-optimization">Performance Optimization</a></li>
<li><a href="https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#monitoring-and-observability">Monitoring and Observability</a></li>
</ol>
<hr>
<h2>System Architecture Overview</h2>
<h3>High-Level System Architecture</h3>
<pre><code class="language-mermaid">graph TB
    subgraph "Client Tier"
        A[Web Browser]
        B[Mobile Application]
        C[API Clients]
    end
    
    subgraph "Load Balancing Tier"
        D[NGINX Load Balancer]
    end
    
    subgraph "Application Tier"
        E[React Frontend]
        F[FastAPI Backend]
    end
    
    subgraph "Processing Tier"
        G[ML Engine]
        H[Data Validator]
        I[Feature Engineer]
    end
    
    subgraph "Data Tier"
        J[(PostgreSQL)]
        K[(Redis Cache)]
        L[File Storage]
    end
    
    subgraph "External Systems"
        M[OBD-II Interface]
        N[CAN Bus Gateway]
        O[BMS Connector]
    end
    
    A --&gt; D
    B --&gt; D
    C --&gt; D
    
    D --&gt; E
    D --&gt; F
    
    F --&gt; G
    F --&gt; H
    F --&gt; I
    
    F --&gt; J
    F --&gt; K
    F --&gt; L
    
    F --&gt; M
    F --&gt; N
    F --&gt; O
</code></pre>
<h3>Component Architecture Matrix</h3>

Tier | Component | Technology | Primary Function
-- | -- | -- | --
Client | Web Browser | React 18, TypeScript | User interface and interaction
Client | Mobile App | React Native | Mobile-first battery monitoring
Client | API Clients | HTTP/REST | Third-party integrations
Load Balancing | NGINX | Reverse Proxy | Traffic distribution and SSL
Application | Frontend | React, Ant Design | Dashboard and visualization
Application | Backend | FastAPI, Python 3.11 | Business logic and API endpoints
Processing | ML Engine | scikit-learn, TensorFlow | Model training and inference
Processing | Data Validator | Pydantic, Pandas | Input validation and cleaning
Processing | Feature Engineer | NumPy, Pandas | Feature transformation pipeline
Data | PostgreSQL | RDBMS | Primary data persistence
Data | Redis | In-memory DB | Caching and session storage
Data | File Storage | Local/S3 | Model artifacts and uploads


<h3>Scalability and Performance Targets</h3>
<ul>
<li><strong>Horizontal Scaling</strong>: Auto-scaling 2-20 instances based on CPU/memory</li>
<li><strong>Database Connections</strong>: 500 max concurrent connections</li>
<li><strong>File Upload Limit</strong>: 100MB per file, 1GB per session</li>
<li><strong>Model Training</strong>: 10 concurrent training jobs maximum</li>
<li><strong>Data Retention</strong>: 5 years battery data, 1 year prediction history</li>
<li><strong>Backup Strategy</strong>: Daily full backup, 15-minute WAL archiving</li>
<li><strong>Disaster Recovery</strong>: RTO &lt; 4 hours, RPO &lt; 15 minutes</li>
</ul>
<p>This technical documentation provides comprehensive coverage of the EV Battery Health Predictor system architecture, designed for enterprise-scale deployment with emphasis on reliability, security, and performance optimization.</p></body></html><!--EndFragment-->
</body>
</html># EV Battery Health Predictor - Technical Wiki

## 📋 Table of Contents

1. [[System Architecture Overview](https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#system-architecture-overview)](#system-architecture-overview)
2. [[Database Design and Data Modeling](https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#database-design-and-data-modeling)](#database-design-and-data-modeling)
3. [[Machine Learning Engine](https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#machine-learning-engine)](#machine-learning-engine)
4. [[API Design and Microservices](https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#api-design-and-microservices)](#api-design-and-microservices)
5. [[Data Processing Pipeline](https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#data-processing-pipeline)](#data-processing-pipeline)
6. [[Frontend Architecture](https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#frontend-architecture)](#frontend-architecture)
7. [[Security and Authentication](https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#security-and-authentication)](#security-and-authentication)
8. [[Deployment and DevOps](https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#deployment-and-devops)](#deployment-and-devops)
9. [[Performance Optimization](https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#performance-optimization)](#performance-optimization)
10. [[Monitoring and Observability](https://claude.ai/chat/57bb9a9c-6fd3-4504-9fe7-03ed7702fad8#monitoring-and-observability)](#monitoring-and-observability)

---

## System Architecture Overview

### High-Level System Architecture

```mermaid
graph TB
    subgraph "Client Tier"
        A[Web Browser]
        B[Mobile Application]
        C[API Clients]
    end
    
    subgraph "Load Balancing Tier"
        D[NGINX Load Balancer]
    end
    
    subgraph "Application Tier"
        E[React Frontend]
        F[FastAPI Backend]
    end
    
    subgraph "Processing Tier"
        G[ML Engine]
        H[Data Validator]
        I[Feature Engineer]
    end
    
    subgraph "Data Tier"
        J[(PostgreSQL)]
        K[(Redis Cache)]
        L[File Storage]
    end
    
    subgraph "External Systems"
        M[OBD-II Interface]
        N[CAN Bus Gateway]
        O[BMS Connector]
    end
    
    A --> D
    B --> D
    C --> D
    
    D --> E
    D --> F
    
    F --> G
    F --> H
    F --> I
    
    F --> J
    F --> K
    F --> L
    
    F --> M
    F --> N
    F --> O
```

### Component Architecture Matrix

| **Tier** | **Component** | **Technology** | **Primary Function** |
|-----------|---------------|----------------|---------------------|
| Client | Web Browser | React 18, TypeScript | User interface and interaction |
| Client | Mobile App | React Native | Mobile-first battery monitoring |
| Client | API Clients | HTTP/REST | Third-party integrations |
| Load Balancing | NGINX | Reverse Proxy | Traffic distribution and SSL |
| Application | Frontend | React, Ant Design | Dashboard and visualization |
| Application | Backend | FastAPI, Python 3.11 | Business logic and API endpoints |
| Processing | ML Engine | scikit-learn, TensorFlow | Model training and inference |
| Processing | Data Validator | Pydantic, Pandas | Input validation and cleaning |
| Processing | Feature Engineer | NumPy, Pandas | Feature transformation pipeline |
| Data | PostgreSQL | RDBMS | Primary data persistence |
| Data | Redis | In-memory DB | Caching and session storage |
| Data | File Storage | Local/S3 | Model artifacts and uploads |

---

## Database Design and Data Modeling

### Entity Relationship Diagram

```mermaid
erDiagram
    USER {
        bigint user_id PK
        varchar username UK
        varchar email UK
        text hashed_password
        varchar first_name
        varchar last_name
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }
    
    VEHICLE {
        bigint vehicle_id PK
        bigint user_id FK
        varchar name
        varchar make
        varchar model
        smallint year
        decimal battery_capacity
        varchar battery_type
        timestamp created_at
        timestamp updated_at
    }
    
    BATTERY_DATA {
        bigint data_id PK
        bigint vehicle_id FK
        decimal state_of_health
        decimal state_of_charge
        decimal voltage
        decimal current
        decimal temperature
        integer cycle_count
        decimal capacity_fade
        decimal internal_resistance
        timestamp measurement_timestamp
        varchar data_source
        timestamp created_at
    }
    
    ML_MODEL {
        bigint model_id PK
        bigint user_id FK
        bigint vehicle_id FK
        varchar model_name
        varchar model_type
        text description
        jsonb parameters
        boolean is_trained
        decimal training_score
        decimal validation_score
        decimal test_score
        varchar model_file_path
        jsonb feature_columns
        varchar target_column
        timestamp created_at
        timestamp updated_at
        timestamp last_trained_at
    }
    
    PREDICTION {
        bigint prediction_id PK
        bigint model_id FK
        jsonb input_data
        decimal predicted_soh
        jsonb confidence_interval
        timestamp estimated_failure_date
        decimal failure_probability
        timestamp prediction_timestamp
        varchar prediction_type
    }
    
    USER ||--o{ VEHICLE : "owns"
    USER ||--o{ ML_MODEL : "creates"
    VEHICLE ||--o{ BATTERY_DATA : "generates"
    VEHICLE ||--o{ ML_MODEL : "trains_on"
    ML_MODEL ||--o{ PREDICTION : "produces"
```

### Database Architecture Specifications

#### **Indexing Strategy**

```sql
-- Primary performance indexes
CREATE INDEX CONCURRENTLY idx_battery_data_vehicle_timestamp 
ON battery_data (vehicle_id, measurement_timestamp DESC);

CREATE INDEX CONCURRENTLY idx_battery_data_soh_timestamp 
ON battery_data (state_of_health, measurement_timestamp DESC);

CREATE INDEX CONCURRENTLY idx_predictions_model_timestamp 
ON predictions (model_id, prediction_timestamp DESC);

-- Composite indexes for complex queries
CREATE INDEX CONCURRENTLY idx_ml_models_user_vehicle_trained 
ON ml_models (user_id, vehicle_id, is_trained);
```

#### **Partitioning Strategy**

- **Time-based partitioning** on `battery_data` table by `measurement_timestamp`
- **Hash partitioning** on `predictions` table by `model_id`
- **Range partitioning** on `users` table by `created_at` for compliance retention

#### **Data Integrity Constraints**

```sql
-- Business logic constraints
ALTER TABLE battery_data ADD CONSTRAINT check_soh_range 
CHECK (state_of_health >= 0 AND state_of_health <= 100);

ALTER TABLE battery_data ADD CONSTRAINT check_soc_range 
CHECK (state_of_charge IS NULL OR (state_of_charge >= 0 AND state_of_charge <= 100));

ALTER TABLE vehicles ADD CONSTRAINT check_year_range 
CHECK (year IS NULL OR (year >= 1990 AND year <= EXTRACT(YEAR FROM NOW()) + 5));
```

---

## Machine Learning Engine

### ML Pipeline Architecture

```mermaid
graph LR
    subgraph "Data Ingestion"
        A[Raw Data Input]
        B[Schema Validation]
        C[Data Sanitization]
    end
    
    subgraph "Feature Engineering"
        D[Feature Extraction]
        E[Feature Transformation]
        F[Feature Selection]
    end
    
    subgraph "Model Training"
        G[Data Splitting]
        H[Algorithm Training]
        I[Model Validation]
        J[Model Persistence]
    end
    
    subgraph "Inference Engine"
        K[Model Loading]
        L[Prediction Generation]
        M[Result Processing]
        N[Output Storage]
    end
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    K --> L
    L --> M
    M --> N
```

### Algorithm Selection Matrix

| **Algorithm** | **Use Case** | **Training Time** | **Inference Speed** | **Interpretability** | **Accuracy** |
|---------------|--------------|-------------------|---------------------|---------------------|--------------|
| Linear Regression | Baseline trends | Very Fast | Very Fast | High | Moderate |
| Polynomial Regression | Non-linear patterns | Fast | Fast | Moderate | Good |
| Random Forest | Robust general purpose | Moderate | Fast | Moderate | Good |
| Support Vector Machine | Complex boundaries | Slow | Moderate | Low | Good |
| Neural Network (MLP) | Deep patterns | Slow | Fast | Low | High |
| LSTM Networks | Sequential dependencies | Very Slow | Moderate | Very Low | High |
| GRU Networks | Optimized sequences | Slow | Moderate | Low | High |

### Feature Engineering Pipeline

#### **Primary Feature Set**
```python
PRIMARY_FEATURES = {
    'state_of_health': 'Target variable for regression',
    'state_of_charge': 'Current charge level (0-100%)',
    'voltage': 'Battery terminal voltage (V)',
    'current': 'Current flow magnitude (A)',
    'temperature': 'Operating temperature (°C)',
    'cycle_count': 'Cumulative charge/discharge cycles'
}
```

#### **Derived Features**
- **Power Metrics**: `voltage * current`, `voltage^2 / internal_resistance`
- **Thermal Features**: `temperature^2`, `temperature - ambient_baseline`
- **Aging Indicators**: `log(cycle_count + 1)`, `capacity_fade / cycle_count`
- **Temporal Features**: `days_since_first_measurement`, `seasonal_component`

#### **Statistical Aggregations**
- **Rolling Windows**: 7-day, 30-day, 90-day moving averages
- **Variance Metrics**: Standard deviation over time windows
- **Trend Analysis**: Linear regression coefficients over periods
- **Anomaly Scores**: Z-scores and isolation forest outputs

---

## API Design and Microservices

### Service Architecture

```mermaid
graph TB
    subgraph "API Gateway"
        A[Request Router]
        B[Authentication Filter]
        C[Rate Limiter]
        D[Request Logger]
    end
    
    subgraph "Core Services"
        E[Auth Service]
        F[User Service]
        G[Vehicle Service]
        H[Data Service]
        I[Model Service]
        J[Prediction Service]
    end
    
    subgraph "Support Services"
        K[File Handler]
        L[Notification Service]
        M[Audit Service]
        N[Cache Manager]
    end
    
    A --> B
    B --> C
    C --> D
    
    D --> E
    D --> F
    D --> G
    D --> H
    D --> I
    D --> J
    
    H --> K
    I --> L
    F --> M
    J --> N
```

### API Endpoint Specifications

#### **Authentication Endpoints**
```
POST   /api/v1/auth/register     - User registration
POST   /api/v1/auth/login        - User authentication
POST   /api/v1/auth/refresh      - Token refresh
DELETE /api/v1/auth/logout       - User logout
GET    /api/v1/auth/profile      - Current user profile
```

#### **Resource Management Endpoints**
```
GET    /api/v1/vehicles                    - List user vehicles
POST   /api/v1/vehicles                    - Create new vehicle
GET    /api/v1/vehicles/{id}               - Get vehicle details
PUT    /api/v1/vehicles/{id}               - Update vehicle
DELETE /api/v1/vehicles/{id}               - Delete vehicle
GET    /api/v1/vehicles/{id}/battery-data  - Get battery data
POST   /api/v1/vehicles/{id}/battery-data  - Add battery data
```

#### **ML Model Endpoints**
```
GET    /api/v1/models                 - List user models
POST   /api/v1/models                 - Create new model
GET    /api/v1/models/{id}            - Get model details
PUT    /api/v1/models/{id}            - Update model
DELETE /api/v1/models/{id}            - Delete model
POST   /api/v1/models/{id}/train      - Train model
GET    /api/v1/models/{id}/metrics    - Get model metrics
```

#### **Prediction Endpoints**
```
POST   /api/v1/predictions/single           - Single prediction
POST   /api/v1/predictions/batch            - Batch predictions
POST   /api/v1/predictions/failure-analysis - Failure prediction
POST   /api/v1/predictions/time-series      - Time series forecast
GET    /api/v1/predictions/history/{id}     - Prediction history
```

### Request/Response Patterns

#### **Standard Response Format**
```json
{
  "success": true,
  "data": {},
  "message": "Operation completed successfully",
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_abc123def456"
}
```

#### **Error Response Format**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input parameters",
    "details": [
      {
        "field": "state_of_health",
        "message": "Must be between 0 and 100"
      }
    ]
  },
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_abc123def456"
}
```

---

## Data Processing Pipeline

### Data Flow Architecture

```mermaid
graph LR
    subgraph "Input Sources"
        A[CSV Files]
        B[Excel Workbooks]
        C[REST APIs]
        D[Real-time Streams]
    end
    
    subgraph "Validation Layer"
        E[Format Parser]
        F[Schema Validator]
        G[Data Transformer]
    end
    
    subgraph "Processing Queue"
        H[Task Queue]
        I[Worker Processes]
        J[Status Monitor]
    end
    
    subgraph "Storage Layer"
        K[Staging Area]
        L[Production DB]
        M[Audit Trail]
    end
    
    A --> E
    B --> E
    C --> E
    D --> E
    
    E --> F
    F --> G
    G --> H
    
    H --> I
    I --> J
    
    I --> K
    K --> L
    I --> M
```

### Data Validation Framework

#### **Schema Validation Rules**

| **Field** | **Type** | **Constraints** | **Validation Logic** |
|-----------|----------|-----------------|---------------------|
| `state_of_health` | Decimal(5,2) | 0.00 ≤ value ≤ 100.00 | Required, primary target |
| `state_of_charge` | Decimal(5,2) | 0.00 ≤ value ≤ 100.00 | Optional, energy level |
| `voltage` | Decimal(6,3) | 0.000 ≤ value ≤ 1000.000 | Optional, electrical potential |
| `current` | Decimal(8,3) | -1000.000 ≤ value ≤ 1000.000 | Optional, signed current flow |
| `temperature` | Decimal(5,2) | -50.00 ≤ value ≤ 100.00 | Optional, operating temperature |
| `cycle_count` | Integer | value ≥ 0 | Optional, cumulative cycles |

#### **Data Quality Metrics**

- **Completeness**: Percentage of non-null values per column
- **Validity**: Percentage of values within acceptable ranges
- **Consistency**: Temporal sequence validation
- **Accuracy**: Statistical outlier detection using IQR method
- **Uniqueness**: Duplicate record identification

#### **Anomaly Detection Pipeline**

1. **Statistical Outliers**: Z-score > 3.0 or IQR-based detection
2. **Temporal Anomalies**: Sudden changes exceeding 3σ from rolling mean
3. **Physical Impossibilities**: SOH increases, negative temperatures below limits
4. **Pattern Deviations**: Isolation Forest algorithm for multivariate outliers

---

## Frontend Architecture

### Component Hierarchy

```mermaid
graph TB
    subgraph "Application Shell"
        A[App Root]
        B[Router Provider]
        C[Layout Manager]
    end
    
    subgraph "Authentication Layer"
        D[Auth Context]
        E[Route Guards]
        F[Login Manager]
    end
    
    subgraph "Feature Modules"
        G[Dashboard Module]
        H[Vehicle Module]
        I[Data Module]
        J[Model Module]
        K[Prediction Module]
    end
    
    subgraph "Shared Components"
        L[Chart Library]
        M[Table Components]
        N[Form Controls]
        O[Modal Dialogs]
    end
    
    subgraph "Service Layer"
        P[API Client]
        Q[Error Handler]
        R[Utility Library]
    end
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    
    E --> G
    E --> H
    E --> I
    E --> J
    E --> K
    
    G --> L
    H --> M
    I --> N
    J --> O
    
    L --> P
    M --> Q
    N --> R
```

### State Management Architecture

#### **Global State Structure**
```typescript
interface ApplicationState {
  authentication: {
    user: User | null;
    token: string | null;
    isLoading: boolean;
    error: string | null;
  };
  vehicles: {
    items: Vehicle[];
    selected: Vehicle | null;
    isLoading: boolean;
    error: string | null;
  };
  models: {
    items: MLModel[];
    training: Record<string, boolean>;
    isLoading: boolean;
    error: string | null;
  };
  predictions: {
    history: Prediction[];
    current: Prediction | null;
    isLoading: boolean;
    error: string | null;
  };
}
```

#### **Performance Optimization Strategies**

- **Code Splitting**: Dynamic imports with React.lazy()
- **Memoization**: React.memo() for expensive components
- **Virtual Scrolling**: react-window for large datasets
- **Bundle Analysis**: Webpack Bundle Analyzer optimization
- **Tree Shaking**: Dead code elimination
- **Image Optimization**: WebP format with fallbacks
- **Service Worker**: Caching strategy for offline functionality

---

## Security and Authentication

### Security Layer Architecture

```mermaid
graph TB
    subgraph "Perimeter Defense"
        A[Web Application Firewall]
        B[DDoS Protection]
        C[Rate Limiting]
    end
    
    subgraph "Application Security"
        D[Input Validation]
        E[Output Encoding]
        F[SQL Injection Prevention]
    end
    
    subgraph "Authentication"
        G[JWT Token System]
        H[Password Hashing]
        I[Multi-Factor Auth]
    end
    
    subgraph "Authorization"
        J[Role-Based Access]
        K[Resource Permissions]
        L[API Key Management]
    end
    
    subgraph "Data Protection"
        M[TLS Encryption]
        N[Database Encryption]
        O[Key Management]
    end
    
    A --> D
    B --> E
    C --> F
    
    D --> G
    E --> H
    F --> I
    
    G --> J
    H --> K
    I --> L
    
    J --> M
    K --> N
    L --> O
```

### Authentication Flow Sequence

```mermaid
sequenceDiagram
    participant Client
    participant API_Gateway
    participant Auth_Service
    participant User_Service
    participant Database
    
    Client->>API_Gateway: POST /auth/login
    API_Gateway->>Auth_Service: Validate credentials
    Auth_Service->>Database: Query user record
    Database-->>Auth_Service: User data + password hash
    Auth_Service->>Auth_Service: Verify password with bcrypt
    
    alt Authentication Success
        Auth_Service->>Auth_Service: Generate JWT token
        Auth_Service-->>API_Gateway: Return token + user info
        API_Gateway-->>Client: 200 OK + JWT token
    else Authentication Failure
        Auth_Service-->>API_Gateway: Authentication failed
        API_Gateway-->>Client: 401 Unauthorized
    end
    
    Note over Client,Database: Subsequent authenticated requests
    
    Client->>API_Gateway: GET /vehicles (with JWT)
    API_Gateway->>Auth_Service: Validate JWT token
    Auth_Service-->>API_Gateway: Token valid + user context
    API_Gateway->>User_Service: Forward request with user ID
    User_Service->>Database: Query user's vehicles
    Database-->>User_Service: Vehicle data
    User_Service-->>API_Gateway: Filtered results
    API_Gateway-->>Client: 200 OK + vehicle list
```

### Security Implementation Specifications

#### **JWT Token Configuration**
```python
JWT_SETTINGS = {
    'algorithm': 'HS256',
    'expiration_delta': timedelta(minutes=30),
    'refresh_delta': timedelta(days=7),
    'issuer': 'ev-battery-predictor',
    'audience': 'api-users'
}
```

#### **Password Security**
```python
BCRYPT_SETTINGS = {
    'rounds': 12,  # Computational cost factor
    'salt_size': 16,  # Random salt bytes
    'hash_length': 60  # Output hash length
}
```

#### **Rate Limiting Configuration**
```python
RATE_LIMITS = {
    'auth_endpoints': '5/minute',
    'api_endpoints': '100/minute',
    'file_uploads': '10/hour',
    'model_training': '5/hour'
}
```

---

## Deployment and DevOps

### Container Architecture

```mermaid
graph TB
    subgraph "Development Environment"
        A[Frontend Container]
        B[Backend Container]
        C[Database Container]
        D[Redis Container]
    end
    
    subgraph "Testing Pipeline"
        E[Unit Tests]
        F[Integration Tests]
        G[E2E Tests]
        H[Security Scans]
    end
    
    subgraph "Production Deployment"
        I[Load Balancer]
        J[Frontend Replicas]
        K[Backend Replicas]
        L[Database Cluster]
        M[Redis Cluster]
    end
    
    subgraph "Monitoring Stack"
        N[Metrics Collector]
        O[Log Aggregator]
        P[Alert Manager]
        Q[Dashboard]
    end
    
    A --> E
    B --> F
    C --> G
    D --> H
    
    E --> J
    F --> K
    G --> L
    H --> M
    
    I --> J
    I --> K
    K --> L
    K --> M
    
    J --> N
    K --> O
    L --> P
    M --> Q
```

### CI/CD Pipeline Configuration

#### **Build Stages**
1. **Source Analysis**: ESLint, Prettier, Type checking
2. **Dependency Audit**: npm audit, safety check
3. **Unit Testing**: Jest, PyTest with coverage reports
4. **Integration Testing**: API contract testing
5. **Security Scanning**: Bandit, OWASP dependency check
6. **Build Artifacts**: Docker image creation
7. **Deploy Staging**: Automated deployment to staging
8. **E2E Testing**: Cypress automation tests
9. **Production Deploy**: Blue-green deployment strategy

#### **Environment Configuration Matrix**

| **Environment** | **Instances** | **Resources** | **Database** | **Monitoring** |
|-----------------|---------------|---------------|--------------|----------------|
| Development | 1x each service | 2 CPU, 4GB RAM | PostgreSQL 15 | Basic logging |
| Testing | 2x backend | 4 CPU, 8GB RAM | PostgreSQL 15 + replicas | Full monitoring |
| Staging | 3x backend | 8 CPU, 16GB RAM | PostgreSQL 15 cluster | Production-like |
| Production | 5x backend | 16 CPU, 32GB RAM | HA PostgreSQL cluster | Full observability |

---

## Performance Optimization

### Caching Strategy

```mermaid
graph LR
    A[Client Request] --> B[CDN Layer]
    B --> C[Application Cache]
    C --> D[Database Cache]
    D --> E[Primary Database]
    
    B -.-> F[Cache Hit: ~10ms]
    C -.-> G[Memory Hit: ~50ms]
    D -.-> H[Buffer Hit: ~100ms]
    E -.-> I[Disk Read: ~500ms]
    
    F --> A
    G --> A
    H --> C
    I --> D
```

### Database Optimization

#### **Index Strategy**
```sql
-- Performance-critical indexes
CREATE INDEX CONCURRENTLY idx_battery_data_vehicle_time_soh 
ON battery_data (vehicle_id, measurement_timestamp DESC, state_of_health);

CREATE INDEX CONCURRENTLY idx_ml_models_user_trained_updated 
ON ml_models (user_id, is_trained, updated_at DESC);

CREATE INDEX CONCURRENTLY idx_predictions_model_timestamp 
ON predictions (model_id, prediction_timestamp DESC);
```

#### **Query Optimization**
- **Prepared Statements**: Pre-compiled query plans
- **Connection Pooling**: PgBouncer with 100 max connections
- **Read Replicas**: 3x read replicas for analytical queries
- **Partitioning**: Monthly partitions for time-series data

#### **Application Performance Metrics**

| **Metric** | **Target** | **Current** | **Monitoring** |
|------------|------------|-------------|----------------|
| API Response Time (p95) | < 200ms | 150ms | Prometheus |
| Database Query Time (p95) | < 100ms | 80ms | PostgreSQL logs |
| Model Training Time | < 10 min | 8 min | Custom metrics |
| Prediction Latency | < 50ms | 35ms | Application metrics |
| Memory Usage | < 80% | 65% | System metrics |
| CPU Utilization | < 70% | 55% | System metrics |

---

## Monitoring and Observability

### Observability Stack

```mermaid
graph TB
    subgraph "Data Collection"
        A[Application Metrics]
        B[System Metrics]
        C[Business Metrics]
        D[Log Streams]
    end
    
    subgraph "Processing"
        E[Prometheus]
        F[Grafana]
        G[Elasticsearch]
        H[Kibana]
    end
    
    subgraph "Alerting"
        I[Alert Manager]
        J[PagerDuty]
        K[Slack Integration]
        L[Email Notifications]
    end
    
    subgraph "Storage"
        M[Time Series DB]
        N[Log Storage]
        O[Metrics Archive]
    end
    
    A --> E
    B --> E
    C --> F
    D --> G
    
    E --> M
    F --> M
    G --> N
    H --> N
    
    E --> I
    I --> J
    I --> K
    I --> L
    
    M --> O
    N --> O
```

### Key Performance Indicators (KPIs)

#### **Technical Metrics**
- **System Uptime**: 99.9% availability target
- **Response Time**: 95th percentile < 200ms
- **Error Rate**: < 0.1% for 4xx/5xx responses
- **Throughput**: 1000+ requests/second capacity

#### **Business Metrics**
- **Model Accuracy**: R² score > 0.85 for production models
- **Prediction Latency**: < 100ms for single predictions
- **Data Processing Rate**: 10,000+ records/minute
- **User Engagement**: Daily active users, session duration

#### **Alerting Thresholds**

| **Alert Level** | **Condition** | **Response Time** | **Escalation** |
|-----------------|---------------|-------------------|----------------|
| Critical | System down, data loss | < 5 minutes | Immediate page |
| Warning | High error rate, slow response | < 15 minutes | Slack notification |
| Info | Deployment, config change | Best effort | Email digest |

### Custom Metrics Implementation

```python
from prometheus_client import Counter, Histogram, Gauge

# Business metrics
model_training_duration = Histogram(
    'ml_model_training_seconds',
    'Time spent training ML models',
    ['model_type', 'vehicle_id']
)

prediction_accuracy = Gauge(
    'ml_model_accuracy_score',
    'R² accuracy score for trained models',
    ['model_id', 'model_type']
)

battery_health_predictions = Counter(
    'battery_predictions_total',
    'Total number of battery health predictions',
    ['prediction_type', 'model_type']
)
```

---

## Technical Specifications Summary

### Production Architecture Specifications

| **Component** | **Technology** | **Version** | **Configuration** |
|---------------|----------------|-------------|-------------------|
| **Frontend** | React + TypeScript | 18.2+ | SPA with code splitting |
| **Backend** | FastAPI + Python | 3.11+ | Async WSGI with Gunicorn |
| **Database** | PostgreSQL | 15+ | Primary + 3 read replicas |
| **Cache** | Redis | 7+ | Cluster mode, 16GB memory |
| **Load Balancer** | NGINX | 1.24+ | SSL termination, compression |
| **Container** | Docker + Compose | 24+ | Multi-stage builds |
| **Monitoring** | Prometheus + Grafana | Latest | 30-day retention |
| **ML Framework** | scikit-learn + TF | 1.3+ / 2.15+ | GPU support optional |

### Scalability and Performance Targets

- **Horizontal Scaling**: Auto-scaling 2-20 instances based on CPU/memory
- **Database Connections**: 500 max concurrent connections
- **File Upload Limit**: 100MB per file, 1GB per session
- **Model Training**: 10 concurrent training jobs maximum
- **Data Retention**: 5 years battery data, 1 year prediction history
- **Backup Strategy**: Daily full backup, 15-minute WAL archiving
- **Disaster Recovery**: RTO < 4 hours, RPO < 15 minutes

This technical documentation provides comprehensive coverage of the EV Battery Health Predictor system architecture, designed for enterprise-scale deployment with emphasis on reliability, security, and performance optimization.