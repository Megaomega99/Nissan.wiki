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
<h3>High-Level Architecture</h3>
<pre><code class="language-mermaid">graph TB
    subgraph "Client Layer"
        WEB[Web Browser]
        MOBILE[Mobile App]
        API_CLIENT[API Clients]
    end
    
    subgraph "Load Balancer"
        LB[NGINX Load Balancer]
    end
    
    subgraph "Application Layer"
        FRONTEND[React Frontend]
        BACKEND[FastAPI Backend]
    end
    
    subgraph "Data Processing"
        ML_ENGINE[ML Processing Engine]
        DATA_VALIDATOR[Data Validation Service]
        FEATURE_ENG[Feature Engineering]
    end
    
    subgraph "Storage Layer"
        POSTGRES[PostgreSQL]
        REDIS[Redis Cache]
        FILE_STORAGE[File Storage]
    end
    
    subgraph "External Services"
        OBD[OBD-II Systems]
        CAN[CAN Bus]
        BMS[Battery Management Systems]
    end
    
    WEB --&gt; LB
    MOBILE --&gt; LB
    API_CLIENT --&gt; LB
    
    LB --&gt; FRONTEND
    LB --&gt; BACKEND
    
    BACKEND --&gt; ML_ENGINE
    BACKEND --&gt; DATA_VALIDATOR
    BACKEND --&gt; FEATURE_ENG
    
    BACKEND --&gt; POSTGRES
    BACKEND --&gt; REDIS
    BACKEND --&gt; FILE_STORAGE
    
    BACKEND --&gt; OBD
    BACKEND --&gt; CAN
    BACKEND --&gt; BMS
    
    classDef mlEngine fill:#e1f5fe
    classDef database fill:#f3e5f5
    classDef cache fill:#ffebee
    classDef backend fill:#e8f5e8
    
    class ML_ENGINE mlEngine
    class POSTGRES database
    class REDIS cache
    class BACKEND backend
</code></pre>
<h3>Component Responsibilities</h3>
<h4>Frontend Layer (React)</h4>
<ul>
<li><strong>User Interface Management</strong>: Single-page application with responsive design</li>
<li><strong>State Management</strong>: Centralized application state using Context API</li>
<li><strong>Data Visualization</strong>: Interactive charts and dashboards using Recharts</li>
<li><strong>Real-time Updates</strong>: WebSocket connections for live data streaming</li>
<li><strong>Authentication Handling</strong>: JWT token management and route protection</li>
</ul>
<h4>Backend Layer (FastAPI)</h4>
<ul>
<li><strong>API Gateway</strong>: RESTful endpoint management with automatic OpenAPI documentation</li>
<li><strong>Business Logic</strong>: Core application logic and workflow orchestration</li>
<li><strong>Authentication &amp; Authorization</strong>: JWT-based security with role-based access control</li>
<li><strong>Data Validation</strong>: Pydantic models for request/response validation</li>
<li><strong>Asynchronous Processing</strong>: Background task management using Celery</li>
</ul>
<h4>Data Processing Engine</h4>
<ul>
<li><strong>ML Model Management</strong>: Training, validation, and prediction services</li>
<li><strong>Feature Engineering</strong>: Automated feature extraction and transformation</li>
<li><strong>Data Preprocessing</strong>: Cleaning, normalization, and outlier detection</li>
<li><strong>Model Versioning</strong>: MLOps pipeline for model lifecycle management</li>
</ul>
<hr>
<h2>Database Design and Data Modeling</h2>
<h3>Entity Relationship Overview</h3>
<pre><code class="language-mermaid">erDiagram
    USERS {
        int id PK
        string username UK
        string email UK
        string hashed_password
        string first_name
        string last_name
        boolean is_active
        datetime created_at
        datetime updated_at
    }
    
    VEHICLES {
        int id PK
        int user_id FK
        string name
        string make
        string model
        int year
        float battery_capacity
        string battery_type
        datetime created_at
        datetime updated_at
    }
    
    BATTERY_DATA {
        int id PK
        int vehicle_id FK
        float state_of_health
        float state_of_charge
        float voltage
        float current
        float temperature
        int cycle_count
        float capacity_fade
        float internal_resistance
        datetime measurement_timestamp
        string data_source
        datetime created_at
    }
    
    ML_MODELS {
        int id PK
        int user_id FK
        int vehicle_id FK
        string name
        string model_type
        string description
        json parameters
        boolean is_trained
        float training_score
        float validation_score
        float test_score
        string model_file_path
        json feature_columns
        string target_column
        datetime created_at
        datetime updated_at
        datetime last_trained_at
    }
    
    PREDICTIONS {
        int id PK
        int model_id FK
        json input_data
        float predicted_soh
        json confidence_interval
        datetime estimated_failure_date
        float failure_probability
        datetime prediction_timestamp
        string prediction_type
    }
    
    USERS ||--o{ VEHICLES : owns
    USERS ||--o{ ML_MODELS : creates
    VEHICLES ||--o{ BATTERY_DATA : generates
    VEHICLES ||--o{ ML_MODELS : trains_on
    ML_MODELS ||--o{ PREDICTIONS : produces
</code></pre>
<h3>Data Modeling Principles</h3>
<h4>Normalization Strategy</h4>
<ul>
<li><strong>Third Normal Form (3NF)</strong>: Eliminates transitive dependencies</li>
<li><strong>Denormalization for Performance</strong>: Strategic redundancy in frequently accessed data</li>
<li><strong>Composite Indexes</strong>: Multi-column indexes for complex query patterns</li>
</ul>
<h4>Data Integrity Constraints</h4>
<ul>
<li><strong>Foreign Key Relationships</strong>: Referential integrity enforcement</li>
<li><strong>Check Constraints</strong>: Data validity rules at database level</li>
<li><strong>Unique Constraints</strong>: Preventing duplicate entries</li>
<li><strong>Not Null Constraints</strong>: Essential field validation</li>
</ul>
<h4>Partitioning Strategy</h4>
<ul>
<li><strong>Time-based Partitioning</strong>: Battery data partitioned by measurement timestamp</li>
<li><strong>Hash Partitioning</strong>: User data distributed across multiple partitions</li>
<li><strong>Range Partitioning</strong>: Vehicle data partitioned by creation date</li>
</ul>
<hr>
<h2>Machine Learning Engine</h2>
<h3>ML Pipeline Architecture</h3>
<pre><code class="language-mermaid">flowchart LR
    subgraph "Data Ingestion"
        RAW[Raw Battery Data]
        VALIDATE[Data Validation]
        CLEAN[Data Cleaning]
    end
    
    subgraph "Feature Engineering"
        EXTRACT[Feature Extraction]
        TRANSFORM[Feature Transformation]
        SELECT[Feature Selection]
    end
    
    subgraph "Model Training"
        SPLIT[Train Test Split]
        TRAIN[Model Training]
        VALIDATE_MODEL[Model Validation]
        PERSIST[Model Persistence]
    end
    
    subgraph "Prediction Engine"
        LOAD[Model Loading]
        PREDICT[Prediction Generation]
        POSTPROCESS[Post Processing]
        STORE[Result Storage]
    end
    
    RAW --&gt; VALIDATE
    VALIDATE --&gt; CLEAN
    CLEAN --&gt; EXTRACT
    EXTRACT --&gt; TRANSFORM
    TRANSFORM --&gt; SELECT
    SELECT --&gt; SPLIT
    SPLIT --&gt; TRAIN
    TRAIN --&gt; VALIDATE_MODEL
    VALIDATE_MODEL --&gt; PERSIST
    PERSIST --&gt; LOAD
    LOAD --&gt; PREDICT
    PREDICT --&gt; POSTPROCESS
    POSTPROCESS --&gt; STORE
    
    classDef ingestion fill:#e3f2fd
    classDef training fill:#e8f5e8
    classDef prediction fill:#fff3e0
    classDef validation fill:#f3e5f5
    
    class RAW,VALIDATE,CLEAN ingestion
    class TRAIN,VALIDATE_MODEL training
    class PREDICT,POSTPROCESS prediction
    class SPLIT,PERSIST validation
</code></pre>
<h3>Algorithm Selection Framework</h3>
<h4>Model Categories and Use Cases</h4>
<p><strong>Classical Models</strong>:</p>
<ul>
<li><strong>Linear Regression</strong>: Simple trends, fast training, interpretable results</li>
<li><strong>Polynomial Regression</strong>: Non-linear patterns, curve fitting, medium complexity</li>
<li><strong>Random Forest</strong>: Robust to noise, feature importance, ensemble method</li>
</ul>
<p><strong>Advanced Models</strong>:</p>
<ul>
<li><strong>Support Vector Machine</strong>: Complex boundaries, kernel methods, high dimensional data</li>
<li><strong>Neural Networks (MLP)</strong>: Non-linear approximation, hidden patterns, universal approximators</li>
</ul>
<p><strong>Time Series Models</strong>:</p>
<ul>
<li><strong>LSTM Networks</strong>: Long-term dependencies, sequential patterns, memory mechanisms</li>
<li><strong>GRU Networks</strong>: Efficient training, simplified architecture, gradient optimization</li>
<li><strong>Perceptron</strong>: Baseline comparison, simple classification, linear separation</li>
</ul>
<h4>Feature Engineering Pipeline</h4>
<p><strong>Primary Features</strong>:</p>
<ul>
<li>State of Health (SOH) - Target variable</li>
<li>State of Charge (SOC) - Charge level</li>
<li>Voltage - Electrical potential</li>
<li>Current - Electrical flow</li>
<li>Temperature - Thermal conditions</li>
<li>Cycle Count - Usage intensity</li>
</ul>
<p><strong>Derived Features</strong>:</p>
<ul>
<li>Power Calculation (Voltage × Current)</li>
<li>Temperature Squared (Thermal stress indicator)</li>
<li>Logarithmic Cycle Count (Non-linear aging)</li>
<li>Degradation Rate (SOH change over time)</li>
<li>Fade per Cycle (Efficiency metric)</li>
</ul>
<p><strong>Statistical Features</strong>:</p>
<ul>
<li>Rolling averages (7, 30, 90 days)</li>
<li>Standard deviations</li>
<li>Trend coefficients</li>
<li>Seasonal decomposition components</li>
</ul>
<h3>Model Training Strategy</h3>
<h4>Cross-Validation Approach</h4>
<ul>
<li><strong>Time Series Split</strong>: Respecting temporal ordering</li>
<li><strong>Walk-Forward Validation</strong>: Progressive model evaluation</li>
<li><strong>Stratified Sampling</strong>: Balanced representation across SOH ranges</li>
</ul>
<h4>Hyperparameter Optimization</h4>
<ul>
<li><strong>Grid Search</strong>: Exhaustive parameter exploration</li>
<li><strong>Random Search</strong>: Efficient parameter sampling</li>
<li><strong>Bayesian Optimization</strong>: Intelligent parameter selection</li>
</ul>
<h4>Model Evaluation Metrics</h4>
<ul>
<li><strong>R² Score</strong>: Variance explanation capability</li>
<li><strong>RMSE</strong>: Absolute prediction accuracy</li>
<li><strong>MAE</strong>: Robust error measurement</li>
<li><strong>MAPE</strong>: Percentage-based interpretability</li>
</ul>
<hr>
<h2>API Design and Microservices</h2>
<h3>RESTful API Architecture</h3>
<pre><code class="language-mermaid">graph TB
    subgraph "API Gateway Layer"
        GATEWAY[API Gateway]
        AUTH[Authentication Middleware]
        RATE[Rate Limiting]
        LOG[Request Logging]
    end
    
    subgraph "Core Services"
        AUTH_SVC[Authentication Service]
        USER_SVC[User Management Service]
        VEHICLE_SVC[Vehicle Management Service]
        DATA_SVC[Battery Data Service]
        MODEL_SVC[ML Model Service]
        PRED_SVC[Prediction Service]
    end
    
    subgraph "Supporting Services"
        FILE_SVC[File Upload Service]
        NOTIF_SVC[Notification Service]
        AUDIT_SVC[Audit Service]
        CACHE_SVC[Caching Service]
    end
    
    GATEWAY --&gt; AUTH
    AUTH --&gt; RATE
    RATE --&gt; LOG
    
    LOG --&gt; AUTH_SVC
    LOG --&gt; USER_SVC
    LOG --&gt; VEHICLE_SVC
    LOG --&gt; DATA_SVC
    LOG --&gt; MODEL_SVC
    LOG --&gt; PRED_SVC
    
    DATA_SVC --&gt; FILE_SVC
    MODEL_SVC --&gt; NOTIF_SVC
    USER_SVC --&gt; AUDIT_SVC
    PRED_SVC --&gt; CACHE_SVC
    
    classDef authService fill:#ffcdd2
    classDef modelService fill:#c8e6c9
    classDef predictionService fill:#bbdefb
    classDef gateway fill:#f3e5f5
    
    class AUTH_SVC authService
    class MODEL_SVC modelService
    class PRED_SVC predictionService
    class GATEWAY gateway
</code></pre>
<h3>Endpoint Design Patterns</h3>
<h4>Resource-Oriented Design</h4>
<ul>
<li><strong>Nouns for Resources</strong>: <code>/vehicles</code>, <code>/models</code>, <code>/predictions</code></li>
<li><strong>HTTP Verbs for Actions</strong>: GET, POST, PUT, DELETE</li>
<li><strong>Hierarchical URLs</strong>: <code>/vehicles/{id}/battery-data</code></li>
<li><strong>Query Parameters</strong>: Filtering, pagination, sorting</li>
</ul>
<h4>Request/Response Standards</h4>
<ul>
<li><strong>JSON Content Type</strong>: Consistent data format</li>
<li><strong>Pydantic Validation</strong>: Automatic request/response validation</li>
<li><strong>Error Handling</strong>: Standardized error response format</li>
<li><strong>Status Codes</strong>: Appropriate HTTP status code usage</li>
</ul>
<h4>Authentication Flow</h4>
<pre><code class="language-mermaid">sequenceDiagram
    participant Client
    participant Gateway
    participant AuthService
    participant ResourceService
    participant Database
    
    Client-&gt;&gt;Gateway: Request with JWT Token
    Gateway-&gt;&gt;AuthService: Validate Token
    AuthService-&gt;&gt;Database: Verify User and Permissions
    Database--&gt;&gt;AuthService: User Information
    AuthService--&gt;&gt;Gateway: Validation Result
    Gateway-&gt;&gt;ResourceService: Authorized Request
    ResourceService-&gt;&gt;Database: Execute Query
    Database--&gt;&gt;ResourceService: Query Result
    ResourceService--&gt;&gt;Gateway: Response Data
    Gateway--&gt;&gt;Client: Final Response
</code></pre>
<hr>
<h2>Data Processing Pipeline</h2>
<h3>Data Ingestion Architecture</h3>
<pre><code class="language-mermaid">flowchart LR
    subgraph "Data Sources"
        CSV[CSV Files]
        EXCEL[Excel Files]
        API[External APIs]
        STREAM[Real-time Streams]
    end
    
    subgraph "Ingestion Layer"
        PARSER[File Parsers]
        VALIDATOR[Schema Validators]
        TRANSFORMER[Data Transformers]
    end
    
    subgraph "Processing Queue"
        QUEUE[Message Queue]
        WORKER[Background Workers]
        MONITOR[Process Monitor]
    end
    
    subgraph "Storage"
        STAGING[Staging Tables]
        PRODUCTION[Production Tables]
        AUDIT[Audit Logs]
    end
    
    CSV --&gt; PARSER
    EXCEL --&gt; PARSER
    API --&gt; PARSER
    STREAM --&gt; PARSER
    
    PARSER --&gt; VALIDATOR
    VALIDATOR --&gt; TRANSFORMER
    TRANSFORMER --&gt; QUEUE
    
    QUEUE --&gt; WORKER
    WORKER --&gt; MONITOR
    
    WORKER --&gt; STAGING
    STAGING --&gt; PRODUCTION
    WORKER --&gt; AUDIT
    
    classDef queue fill:#e1f5fe
    classDef worker fill:#f3e5f5
    classDef production fill:#e8f5e8
    classDef parser fill:#fff3e0
    
    class QUEUE queue
    class WORKER worker
    class PRODUCTION production
    class PARSER parser
</code></pre>
<h3>Data Quality Framework</h3>
<h4>Validation Rules</h4>
<ul>
<li><strong>Range Checks</strong>: SOH (0-100%), voltage limits, temperature bounds</li>
<li><strong>Consistency Checks</strong>: Temporal ordering, logical relationships</li>
<li><strong>Completeness Checks</strong>: Required field validation</li>
<li><strong>Anomaly Detection</strong>: Statistical outlier identification</li>
</ul>
<h4>Data Cleaning Pipeline</h4>
<ul>
<li><strong>Missing Value Imputation</strong>: KNN imputation, median filling</li>
<li><strong>Outlier Removal</strong>: IQR method, Z-score filtering</li>
<li><strong>Noise Reduction</strong>: Smoothing algorithms, filtering techniques</li>
<li><strong>Standardization</strong>: Unit conversion, format normalization</li>
</ul>
<h4>Data Lineage Tracking</h4>
<ul>
<li><strong>Source Attribution</strong>: Original data source identification</li>
<li><strong>Transformation History</strong>: Complete processing audit trail</li>
<li><strong>Version Control</strong>: Data version management</li>
<li><strong>Impact Analysis</strong>: Downstream effect tracking</li>
</ul>
<hr>
<h2>Frontend Architecture</h2>
<h3>Component Architecture</h3>
<pre><code class="language-mermaid">graph TB
    subgraph "App Shell"
        APP[App Component]
        ROUTER[React Router]
        LAYOUT[Layout Component]
    end
    
    subgraph "Authentication"
        AUTH_CONTEXT[Auth Context]
        PROTECTED[Protected Routes]
        LOGIN[Login Component]
    end
    
    subgraph "Core Pages"
        DASHBOARD[Dashboard]
        VEHICLES[Vehicle Management]
        DATA_UPLOAD[Data Upload]
        MODELS[ML Models]
        PREDICTIONS[Predictions]
    end
    
    subgraph "Shared Components"
        CHARTS[Chart Components]
        TABLES[Data Tables]
        FORMS[Form Components]
        MODALS[Modal Components]
    end
    
    subgraph "Services"
        API_SERVICE[API Service]
        ERROR_HANDLER[Error Handler]
        UTILS[Utility Functions]
    end
    
    APP --&gt; ROUTER
    ROUTER --&gt; LAYOUT
    LAYOUT --&gt; AUTH_CONTEXT
    AUTH_CONTEXT --&gt; PROTECTED
    PROTECTED --&gt; LOGIN
    
    PROTECTED --&gt; DASHBOARD
    PROTECTED --&gt; VEHICLES
    PROTECTED --&gt; DATA_UPLOAD
    PROTECTED --&gt; MODELS
    PROTECTED --&gt; PREDICTIONS
    
    DASHBOARD --&gt; CHARTS
    VEHICLES --&gt; TABLES
    DATA_UPLOAD --&gt; FORMS
    MODELS --&gt; MODALS
    
    CHARTS --&gt; API_SERVICE
    TABLES --&gt; ERROR_HANDLER
    FORMS --&gt; UTILS
    
    classDef authContext fill:#ffcdd2
    classDef apiService fill:#c8e6c9
    classDef charts fill:#bbdefb
    classDef forms fill:#fff3e0
    
    class AUTH_CONTEXT authContext
    class API_SERVICE apiService
    class CHARTS charts
    class FORMS forms
</code></pre>
<h3>State Management Strategy</h3>
<h4>Context API Usage</h4>
<ul>
<li><strong>Authentication State</strong>: User information and token management</li>
<li><strong>Application State</strong>: Global application settings and preferences</li>
<li><strong>Data State</strong>: Cached API responses and optimistic updates</li>
</ul>
<h4>Component Lifecycle Management</h4>
<ul>
<li><strong>Mounting</strong>: Data fetching and initialization</li>
<li><strong>Updating</strong>: State synchronization and re-rendering optimization</li>
<li><strong>Unmounting</strong>: Cleanup and memory management</li>
</ul>
<h4>Performance Optimization</h4>
<ul>
<li><strong>Lazy Loading</strong>: Code splitting and dynamic imports</li>
<li><strong>Memoization</strong>: React.memo and useMemo optimization</li>
<li><strong>Virtual Scrolling</strong>: Large dataset rendering optimization</li>
<li><strong>Bundle Optimization</strong>: Webpack optimization strategies</li>
</ul>
<hr>
<h2>Security and Authentication</h2>
<h3>Security Architecture</h3>
<pre><code class="language-mermaid">graph TB
    subgraph "External Threats"
        DDOS[DDoS Attacks]
        INJECTION[SQL Injection]
        XSS[Cross-Site Scripting]
        CSRF[Cross-Site Request Forgery]
    end
    
    subgraph "Security Layers"
        WAF[Web Application Firewall]
        RATE_LIMIT[Rate Limiting]
        INPUT_VAL[Input Validation]
        OUTPUT_ENC[Output Encoding]
    end
    
    subgraph "Authentication"
        JWT[JWT Tokens]
        BCRYPT[Password Hashing]
        MFA[Multi-Factor Auth]
        RBAC[Role-Based Access]
    end
    
    subgraph "Data Protection"
        ENCRYPT_TRANSIT[TLS Encryption]
        ENCRYPT_REST[Database Encryption]
        KEY_MGMT[Key Management]
        AUDIT_LOG[Audit Logging]
    end
    
    DDOS --&gt; WAF
    INJECTION --&gt; INPUT_VAL
    XSS --&gt; OUTPUT_ENC
    CSRF --&gt; RATE_LIMIT
    
    WAF --&gt; JWT
    INPUT_VAL --&gt; BCRYPT
    OUTPUT_ENC --&gt; MFA
    RATE_LIMIT --&gt; RBAC
    
    JWT --&gt; ENCRYPT_TRANSIT
    BCRYPT --&gt; ENCRYPT_REST
    MFA --&gt; KEY_MGMT
    RBAC --&gt; AUDIT_LOG
    
    classDef waf fill:#ffcdd2
    classDef jwt fill:#c8e6c9
    classDef encrypt fill:#bbdefb
    classDef validation fill:#f3e5f5
    
    class WAF waf
    class JWT jwt
    class ENCRYPT_TRANSIT encrypt
    class INPUT_VAL validation
</code></pre>
<h3>Authentication Flow</h3>
<h4>JWT Token Lifecycle</h4>
<ol>
<li><strong>Token Generation</strong>: Upon successful login with configurable expiration</li>
<li><strong>Token Validation</strong>: Middleware verification on each protected request</li>
<li><strong>Token Refresh</strong>: Automatic renewal before expiration</li>
<li><strong>Token Revocation</strong>: Logout and security breach handling</li>
</ol>
<h4>Authorization Patterns</h4>
<ul>
<li><strong>Resource-Based</strong>: User can only access their own vehicles and models</li>
<li><strong>Operation-Based</strong>: Different permissions for read/write/admin operations</li>
<li><strong>Hierarchical</strong>: Super-admin &gt; Admin &gt; User permission levels</li>
</ul>
<h3>Data Privacy Implementation</h3>
<h4>GDPR Compliance</h4>
<ul>
<li><strong>Right to Access</strong>: User data export functionality</li>
<li><strong>Right to Rectification</strong>: Data correction mechanisms</li>
<li><strong>Right to Erasure</strong>: Complete data deletion capabilities</li>
<li><strong>Data Portability</strong>: Standardized export formats</li>
</ul>
<h4>Encryption Standards</h4>
<ul>
<li><strong>Transport Layer</strong>: TLS 1.3 for all client-server communication</li>
<li><strong>Storage Layer</strong>: AES-256 for sensitive data at rest</li>
<li><strong>Key Management</strong>: Secure key rotation and distribution</li>
<li><strong>Certificate Management</strong>: Automated SSL certificate renewal</li>
</ul>
<hr>
<h2>Deployment and DevOps</h2>
<h3>Containerization Strategy</h3>
<pre><code class="language-mermaid">graph TB
    subgraph "Development"
        DEV_FE[Frontend Container]
        DEV_BE[Backend Container]
        DEV_DB[Database Container]
    end
    
    subgraph "Testing"
        TEST_FE[Frontend Tests]
        TEST_BE[Backend Tests]
        TEST_INT[Integration Tests]
    end
    
    subgraph "Production"
        PROD_LB[Load Balancer]
        PROD_FE[Frontend Instances]
        PROD_BE[Backend Instances]
        PROD_DB[Database Cluster]
        PROD_CACHE[Redis Cluster]
    end
    
    subgraph "Monitoring"
        METRICS[Metrics Collection]
        LOGS[Log Aggregation]
        ALERTS[Alert Manager]
    end
    
    DEV_FE --&gt; TEST_FE
    DEV_BE --&gt; TEST_BE
    DEV_DB --&gt; TEST_INT
    
    TEST_FE --&gt; PROD_FE
    TEST_BE --&gt; PROD_BE
    TEST_INT --&gt; PROD_DB
    
    PROD_LB --&gt; PROD_FE
    PROD_LB --&gt; PROD_BE
    PROD_BE --&gt; PROD_DB
    PROD_BE --&gt; PROD_CACHE
    
    PROD_FE --&gt; METRICS
    PROD_BE --&gt; LOGS
    PROD_DB --&gt; ALERTS
    
    classDef development fill:#e3f2fd
    classDef production fill:#e8f5e8
    classDef monitoring fill:#fff3e0
    classDef testing fill:#ffebee
    
    class DEV_FE,DEV_BE,DEV_DB development
    class PROD_FE,PROD_BE,PROD_DB production
    class METRICS,LOGS,ALERTS monitoring
    class TEST_FE,TEST_BE,TEST_INT testing
</code></pre>
<h3>CI/CD Pipeline</h3>
<h4>Build Process</h4>
<ol>
<li><strong>Source Control</strong>: Git-based version management</li>
<li><strong>Dependency Management</strong>: Automated dependency resolution</li>
<li><strong>Code Quality</strong>: Linting, type checking, security scanning</li>
<li><strong>Testing</strong>: Unit tests, integration tests, end-to-end tests</li>
<li><strong>Build Optimization</strong>: Asset optimization and bundling</li>
</ol>
<h4>Deployment Strategy</h4>
<ul>
<li><strong>Blue-Green Deployment</strong>: Zero-downtime deployments</li>
<li><strong>Rolling Updates</strong>: Gradual instance replacement</li>
<li><strong>Canary Releases</strong>: Feature flag controlled rollouts</li>
<li><strong>Rollback Mechanisms</strong>: Automated failure detection and reversion</li>
</ul>
<h4>Environment Management</h4>
<ul>
<li><strong>Development</strong>: Local development with hot reloading</li>
<li><strong>Staging</strong>: Production-like environment for final testing</li>
<li><strong>Production</strong>: High-availability multi-instance deployment</li>
<li><strong>DR Environment</strong>: Disaster recovery with automated failover</li>
</ul>
<hr>
<h2>Performance Optimization</h2>
<h3>Database Performance</h3>
<h4>Query Optimization</h4>
<ul>
<li><strong>Index Strategy</strong>: Composite indexes for complex queries</li>
<li><strong>Query Analysis</strong>: EXPLAIN plan optimization</li>
<li><strong>Connection Pooling</strong>: Efficient connection management</li>
<li><strong>Read Replicas</strong>: Distributed read operations</li>
</ul>
<h4>Caching Layers</h4>
<pre><code class="language-mermaid">graph LR
    CLIENT[Client Request]
    CDN[CDN Cache]
    APP[Application Cache]
    DB_CACHE[Database Cache]
    DATABASE[Database]
    
    CLIENT --&gt; CDN
    CDN --&gt; APP
    APP --&gt; DB_CACHE
    DB_CACHE --&gt; DATABASE
    
    CDN -.-&gt;|Cache Hit| CLIENT
    APP -.-&gt;|Memory Hit| CLIENT
    DB_CACHE -.-&gt;|Buffer Hit| APP
    
    classDef cdn fill:#e3f2fd
    classDef app fill:#f1f8e9
    classDef dbCache fill:#fff3e0
    classDef database fill:#ffebee
    
    class CDN cdn
    class APP app
    class DB_CACHE dbCache
    class DATABASE database
</code></pre>
<h3>Application Performance</h3>
<h4>Backend Optimization</h4>
<ul>
<li><strong>Asynchronous Processing</strong>: Non-blocking I/O operations</li>
<li><strong>Request Batching</strong>: Multiple operations per request</li>
<li><strong>Response Compression</strong>: Gzip compression for large payloads</li>
<li><strong>Memory Management</strong>: Efficient memory usage patterns</li>
</ul>
<h4>Frontend Optimization</h4>
<ul>
<li><strong>Code Splitting</strong>: Lazy loading of components</li>
<li><strong>Tree Shaking</strong>: Unused code elimination</li>
<li><strong>Image Optimization</strong>: WebP format and responsive images</li>
<li><strong>Service Worker</strong>: Offline functionality and caching</li>
</ul>
<h4>ML Model Performance</h4>
<ul>
<li><strong>Model Quantization</strong>: Reduced precision for faster inference</li>
<li><strong>Batch Prediction</strong>: Multiple predictions per request</li>
<li><strong>Model Caching</strong>: In-memory model storage</li>
<li><strong>Parallel Processing</strong>: Multi-threaded training and prediction</li>
</ul>
<hr>
<h2>Monitoring and Observability</h2>
<h3>Monitoring Stack</h3>
<pre><code class="language-mermaid">graph TB
    subgraph "Data Collection"
        APP_METRICS[Application Metrics]
        SYS_METRICS[System Metrics]
        LOG_DATA[Log Data]
        TRACE_DATA[Trace Data]
    end
    
    subgraph "Processing"
        AGGREGATOR[Data Aggregator]
        PROCESSOR[Stream Processor]
        ENRICHER[Data Enricher]
    end
    
    subgraph "Storage"
        TSDB[Time Series DB]
        LOG_STORE[Log Storage]
        TRACE_STORE[Trace Storage]
    end
    
    subgraph "Visualization"
        DASHBOARD[Monitoring Dashboard]
        ALERTS[Alert System]
        REPORTS[Automated Reports]
    end
    
    APP_METRICS --&gt; AGGREGATOR
    SYS_METRICS --&gt; PROCESSOR
    LOG_DATA --&gt; ENRICHER
    TRACE_DATA --&gt; PROCESSOR
    
    AGGREGATOR --&gt; TSDB
    PROCESSOR --&gt; LOG_STORE
    ENRICHER --&gt; TRACE_STORE
    
    TSDB --&gt; DASHBOARD
    LOG_STORE --&gt; ALERTS
    TRACE_STORE --&gt; REPORTS
    
    classDef tsdb fill:#e3f2fd
    classDef dashboard fill:#e8f5e8
    classDef alerts fill:#ffcdd2
    classDef processing fill:#f3e5f5
    
    class TSDB tsdb
    class DASHBOARD dashboard
    class ALERTS alerts
    class AGGREGATOR,PROCESSOR,ENRICHER processing
</code></pre>
<h3>Key Performance Indicators</h3>
<h4>System Metrics</h4>
<ul>
<li><strong>Response Time</strong>: API endpoint latency (95th percentile)</li>
<li><strong>Throughput</strong>: Requests per second capacity</li>
<li><strong>Error Rate</strong>: 4xx/5xx response percentage</li>
<li><strong>Availability</strong>: System uptime percentage</li>
</ul>
<h4>Business Metrics</h4>
<ul>
<li><strong>Model Accuracy</strong>: Prediction accuracy trends</li>
<li><strong>User Engagement</strong>: Active user metrics</li>
<li><strong>Data Quality</strong>: Data completeness and validity</li>
<li><strong>Processing Efficiency</strong>: ML training and prediction times</li>
</ul>
<h4>Resource Utilization</h4>
<ul>
<li><strong>CPU Usage</strong>: Server resource consumption</li>
<li><strong>Memory Usage</strong>: Application memory footprint</li>
<li><strong>Storage Usage</strong>: Database growth trends</li>
<li><strong>Network I/O</strong>: Bandwidth utilization patterns</li>
</ul>
<h3>Alerting Strategy</h3>
<h4>Alert Classifications</h4>
<ul>
<li><strong>Critical</strong>: System down, data loss, security breaches</li>
<li><strong>Warning</strong>: Performance degradation, high error rates</li>
<li><strong>Info</strong>: Deployment events, configuration changes</li>
</ul>
<h4>Alert Routing</h4>
<ul>
<li><strong>On-Call Rotation</strong>: Automated escalation procedures</li>
<li><strong>Channel Integration</strong>: Slack, email, SMS notifications</li>
<li><strong>Incident Management</strong>: Automated ticket creation</li>
<li><strong>Post-Mortem</strong>: Automated incident documentation</li>
</ul>
<hr>
<h2>Technical Specifications Summary</h2>
<h3>Technology Stack Overview</h3>

Layer | Technology | Purpose
-- | -- | --
Frontend | React 18, TypeScript | Modern UI development
Backend | FastAPI, Python 3.11 | High-performance API
Database | PostgreSQL 15 | ACID-compliant data storage
Cache | Redis 7 | Session and data caching
ML Framework | scikit-learn, TensorFlow | Machine learning algorithms
Containerization | Docker, Docker Compose | Environment consistency
Web Server | NGINX | Load balancing and SSL
Monitoring | Prometheus, Grafana | System observability


<h3>Scalability Specifications</h3>
<ul>
<li><strong>Horizontal Scaling</strong>: Auto-scaling groups with load balancers</li>
<li><strong>Database Sharding</strong>: Partitioned data across multiple instances</li>
<li><strong>Microservice Architecture</strong>: Independent service scaling</li>
<li><strong>CDN Integration</strong>: Global content distribution</li>
<li><strong>Multi-Region Deployment</strong>: Geographic redundancy support</li>
</ul>
<h3>Performance Benchmarks</h3>
<ul>
<li><strong>API Response Time</strong>: &lt; 100ms for 95% of requests</li>
<li><strong>Model Training</strong>: &lt; 10 minutes for complex models</li>
<li><strong>Concurrent Users</strong>: 10,000+ simultaneous connections</li>
<li><strong>Data Throughput</strong>: 1GB+ data processing per minute</li>
<li><strong>Prediction Latency</strong>: &lt; 50ms for individual predictions</li>
</ul>
<hr>
<h2>Troubleshooting GitHub Mermaid Issues</h2>
<h3>Common Problems and Solutions</h3>
<h4>Problem: Diagrams not rendering in GitHub</h4>
<p><strong>Cause</strong>: GitHub has limited Mermaid support and certain syntax elements cause parsing failures.</p>
<p><strong>Solutions</strong>:</p>
<ol>
<li><strong>Use basic syntax</strong>: Avoid complex styling and emojis</li>
<li><strong>Test locally</strong>: Use Mermaid Live Editor before committing</li>
<li><strong>Alternative formats</strong>: Consider using PNG images for complex diagrams</li>
<li><strong>Simplified versions</strong>: Create GitHub-compatible simplified versions</li>
</ol>
<h4>Problem: Styling not applied</h4>
<p><strong>Cause</strong>: GitHub strips custom CSS and advanced styling.</p>
<p><strong>Solution</strong>: Use basic <code>classDef</code> declarations instead of inline styles.</p>
<h4>Problem: Large diagrams not displaying</h4>
<p><strong>Cause</strong>: GitHub has size limits for Mermaid rendering.</p>
<p><strong>Solution</strong>: Break complex diagrams into smaller, focused diagrams.</p>
<p>This technical wiki provides comprehensive documentation of the EV Battery Health Predictor system architecture, enabling development teams, system administrators, and technical stakeholders to understand, maintain, and extend the platform effectively.</p></body></html><!--EndFragment-->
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

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Browser]
        MOBILE[Mobile App]
        API_CLIENT[API Clients]
    end
    
    subgraph "Load Balancer"
        LB[NGINX Load Balancer]
    end
    
    subgraph "Application Layer"
        FRONTEND[React Frontend]
        BACKEND[FastAPI Backend]
    end
    
    subgraph "Data Processing"
        ML_ENGINE[ML Processing Engine]
        DATA_VALIDATOR[Data Validation Service]
        FEATURE_ENG[Feature Engineering]
    end
    
    subgraph "Storage Layer"
        POSTGRES[PostgreSQL]
        REDIS[Redis Cache]
        FILE_STORAGE[File Storage]
    end
    
    subgraph "External Services"
        OBD[OBD-II Systems]
        CAN[CAN Bus]
        BMS[Battery Management Systems]
    end
    
    WEB --> LB
    MOBILE --> LB
    API_CLIENT --> LB
    
    LB --> FRONTEND
    LB --> BACKEND
    
    BACKEND --> ML_ENGINE
    BACKEND --> DATA_VALIDATOR
    BACKEND --> FEATURE_ENG
    
    BACKEND --> POSTGRES
    BACKEND --> REDIS
    BACKEND --> FILE_STORAGE
    
    BACKEND --> OBD
    BACKEND --> CAN
    BACKEND --> BMS
    
    classDef mlEngine fill:#e1f5fe
    classDef database fill:#f3e5f5
    classDef cache fill:#ffebee
    classDef backend fill:#e8f5e8
    
    class ML_ENGINE mlEngine
    class POSTGRES database
    class REDIS cache
    class BACKEND backend
```

### Component Responsibilities

#### Frontend Layer (React)
- **User Interface Management**: Single-page application with responsive design
- **State Management**: Centralized application state using Context API
- **Data Visualization**: Interactive charts and dashboards using Recharts
- **Real-time Updates**: WebSocket connections for live data streaming
- **Authentication Handling**: JWT token management and route protection

#### Backend Layer (FastAPI)
- **API Gateway**: RESTful endpoint management with automatic OpenAPI documentation
- **Business Logic**: Core application logic and workflow orchestration
- **Authentication & Authorization**: JWT-based security with role-based access control
- **Data Validation**: Pydantic models for request/response validation
- **Asynchronous Processing**: Background task management using Celery

#### Data Processing Engine
- **ML Model Management**: Training, validation, and prediction services
- **Feature Engineering**: Automated feature extraction and transformation
- **Data Preprocessing**: Cleaning, normalization, and outlier detection
- **Model Versioning**: MLOps pipeline for model lifecycle management

---

## Database Design and Data Modeling

### Entity Relationship Overview

```mermaid
erDiagram
    USERS {
        int id PK
        string username UK
        string email UK
        string hashed_password
        string first_name
        string last_name
        boolean is_active
        datetime created_at
        datetime updated_at
    }
    
    VEHICLES {
        int id PK
        int user_id FK
        string name
        string make
        string model
        int year
        float battery_capacity
        string battery_type
        datetime created_at
        datetime updated_at
    }
    
    BATTERY_DATA {
        int id PK
        int vehicle_id FK
        float state_of_health
        float state_of_charge
        float voltage
        float current
        float temperature
        int cycle_count
        float capacity_fade
        float internal_resistance
        datetime measurement_timestamp
        string data_source
        datetime created_at
    }
    
    ML_MODELS {
        int id PK
        int user_id FK
        int vehicle_id FK
        string name
        string model_type
        string description
        json parameters
        boolean is_trained
        float training_score
        float validation_score
        float test_score
        string model_file_path
        json feature_columns
        string target_column
        datetime created_at
        datetime updated_at
        datetime last_trained_at
    }
    
    PREDICTIONS {
        int id PK
        int model_id FK
        json input_data
        float predicted_soh
        json confidence_interval
        datetime estimated_failure_date
        float failure_probability
        datetime prediction_timestamp
        string prediction_type
    }
    
    USERS ||--o{ VEHICLES : owns
    USERS ||--o{ ML_MODELS : creates
    VEHICLES ||--o{ BATTERY_DATA : generates
    VEHICLES ||--o{ ML_MODELS : trains_on
    ML_MODELS ||--o{ PREDICTIONS : produces
```

### Data Modeling Principles

#### Normalization Strategy
- **Third Normal Form (3NF)**: Eliminates transitive dependencies
- **Denormalization for Performance**: Strategic redundancy in frequently accessed data
- **Composite Indexes**: Multi-column indexes for complex query patterns

#### Data Integrity Constraints
- **Foreign Key Relationships**: Referential integrity enforcement
- **Check Constraints**: Data validity rules at database level
- **Unique Constraints**: Preventing duplicate entries
- **Not Null Constraints**: Essential field validation

#### Partitioning Strategy
- **Time-based Partitioning**: Battery data partitioned by measurement timestamp
- **Hash Partitioning**: User data distributed across multiple partitions
- **Range Partitioning**: Vehicle data partitioned by creation date

---

## Machine Learning Engine

### ML Pipeline Architecture

```mermaid
flowchart LR
    subgraph "Data Ingestion"
        RAW[Raw Battery Data]
        VALIDATE[Data Validation]
        CLEAN[Data Cleaning]
    end
    
    subgraph "Feature Engineering"
        EXTRACT[Feature Extraction]
        TRANSFORM[Feature Transformation]
        SELECT[Feature Selection]
    end
    
    subgraph "Model Training"
        SPLIT[Train Test Split]
        TRAIN[Model Training]
        VALIDATE_MODEL[Model Validation]
        PERSIST[Model Persistence]
    end
    
    subgraph "Prediction Engine"
        LOAD[Model Loading]
        PREDICT[Prediction Generation]
        POSTPROCESS[Post Processing]
        STORE[Result Storage]
    end
    
    RAW --> VALIDATE
    VALIDATE --> CLEAN
    CLEAN --> EXTRACT
    EXTRACT --> TRANSFORM
    TRANSFORM --> SELECT
    SELECT --> SPLIT
    SPLIT --> TRAIN
    TRAIN --> VALIDATE_MODEL
    VALIDATE_MODEL --> PERSIST
    PERSIST --> LOAD
    LOAD --> PREDICT
    PREDICT --> POSTPROCESS
    POSTPROCESS --> STORE
    
    classDef ingestion fill:#e3f2fd
    classDef training fill:#e8f5e8
    classDef prediction fill:#fff3e0
    classDef validation fill:#f3e5f5
    
    class RAW,VALIDATE,CLEAN ingestion
    class TRAIN,VALIDATE_MODEL training
    class PREDICT,POSTPROCESS prediction
    class SPLIT,PERSIST validation
```

### Algorithm Selection Framework

#### Model Categories and Use Cases

**Classical Models**:
- **Linear Regression**: Simple trends, fast training, interpretable results
- **Polynomial Regression**: Non-linear patterns, curve fitting, medium complexity
- **Random Forest**: Robust to noise, feature importance, ensemble method

**Advanced Models**:
- **Support Vector Machine**: Complex boundaries, kernel methods, high dimensional data
- **Neural Networks (MLP)**: Non-linear approximation, hidden patterns, universal approximators

**Time Series Models**:
- **LSTM Networks**: Long-term dependencies, sequential patterns, memory mechanisms
- **GRU Networks**: Efficient training, simplified architecture, gradient optimization
- **Perceptron**: Baseline comparison, simple classification, linear separation

#### Feature Engineering Pipeline

**Primary Features**:
- State of Health (SOH) - Target variable
- State of Charge (SOC) - Charge level
- Voltage - Electrical potential
- Current - Electrical flow
- Temperature - Thermal conditions
- Cycle Count - Usage intensity

**Derived Features**:
- Power Calculation (Voltage × Current)
- Temperature Squared (Thermal stress indicator)
- Logarithmic Cycle Count (Non-linear aging)
- Degradation Rate (SOH change over time)
- Fade per Cycle (Efficiency metric)

**Statistical Features**:
- Rolling averages (7, 30, 90 days)
- Standard deviations
- Trend coefficients
- Seasonal decomposition components

### Model Training Strategy

#### Cross-Validation Approach
- **Time Series Split**: Respecting temporal ordering
- **Walk-Forward Validation**: Progressive model evaluation
- **Stratified Sampling**: Balanced representation across SOH ranges

#### Hyperparameter Optimization
- **Grid Search**: Exhaustive parameter exploration
- **Random Search**: Efficient parameter sampling
- **Bayesian Optimization**: Intelligent parameter selection

#### Model Evaluation Metrics
- **R² Score**: Variance explanation capability
- **RMSE**: Absolute prediction accuracy
- **MAE**: Robust error measurement
- **MAPE**: Percentage-based interpretability

---

## API Design and Microservices

### RESTful API Architecture

```mermaid
graph TB
    subgraph "API Gateway Layer"
        GATEWAY[API Gateway]
        AUTH[Authentication Middleware]
        RATE[Rate Limiting]
        LOG[Request Logging]
    end
    
    subgraph "Core Services"
        AUTH_SVC[Authentication Service]
        USER_SVC[User Management Service]
        VEHICLE_SVC[Vehicle Management Service]
        DATA_SVC[Battery Data Service]
        MODEL_SVC[ML Model Service]
        PRED_SVC[Prediction Service]
    end
    
    subgraph "Supporting Services"
        FILE_SVC[File Upload Service]
        NOTIF_SVC[Notification Service]
        AUDIT_SVC[Audit Service]
        CACHE_SVC[Caching Service]
    end
    
    GATEWAY --> AUTH
    AUTH --> RATE
    RATE --> LOG
    
    LOG --> AUTH_SVC
    LOG --> USER_SVC
    LOG --> VEHICLE_SVC
    LOG --> DATA_SVC
    LOG --> MODEL_SVC
    LOG --> PRED_SVC
    
    DATA_SVC --> FILE_SVC
    MODEL_SVC --> NOTIF_SVC
    USER_SVC --> AUDIT_SVC
    PRED_SVC --> CACHE_SVC
    
    classDef authService fill:#ffcdd2
    classDef modelService fill:#c8e6c9
    classDef predictionService fill:#bbdefb
    classDef gateway fill:#f3e5f5
    
    class AUTH_SVC authService
    class MODEL_SVC modelService
    class PRED_SVC predictionService
    class GATEWAY gateway
```

### Endpoint Design Patterns

#### Resource-Oriented Design
- **Nouns for Resources**: `/vehicles`, `/models`, `/predictions`
- **HTTP Verbs for Actions**: GET, POST, PUT, DELETE
- **Hierarchical URLs**: `/vehicles/{id}/battery-data`
- **Query Parameters**: Filtering, pagination, sorting

#### Request/Response Standards
- **JSON Content Type**: Consistent data format
- **Pydantic Validation**: Automatic request/response validation
- **Error Handling**: Standardized error response format
- **Status Codes**: Appropriate HTTP status code usage

#### Authentication Flow
```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant AuthService
    participant ResourceService
    participant Database
    
    Client->>Gateway: Request with JWT Token
    Gateway->>AuthService: Validate Token
    AuthService->>Database: Verify User and Permissions
    Database-->>AuthService: User Information
    AuthService-->>Gateway: Validation Result
    Gateway->>ResourceService: Authorized Request
    ResourceService->>Database: Execute Query
    Database-->>ResourceService: Query Result
    ResourceService-->>Gateway: Response Data
    Gateway-->>Client: Final Response
```

---

## Data Processing Pipeline

### Data Ingestion Architecture

```mermaid
flowchart LR
    subgraph "Data Sources"
        CSV[CSV Files]
        EXCEL[Excel Files]
        API[External APIs]
        STREAM[Real-time Streams]
    end
    
    subgraph "Ingestion Layer"
        PARSER[File Parsers]
        VALIDATOR[Schema Validators]
        TRANSFORMER[Data Transformers]
    end
    
    subgraph "Processing Queue"
        QUEUE[Message Queue]
        WORKER[Background Workers]
        MONITOR[Process Monitor]
    end
    
    subgraph "Storage"
        STAGING[Staging Tables]
        PRODUCTION[Production Tables]
        AUDIT[Audit Logs]
    end
    
    CSV --> PARSER
    EXCEL --> PARSER
    API --> PARSER
    STREAM --> PARSER
    
    PARSER --> VALIDATOR
    VALIDATOR --> TRANSFORMER
    TRANSFORMER --> QUEUE
    
    QUEUE --> WORKER
    WORKER --> MONITOR
    
    WORKER --> STAGING
    STAGING --> PRODUCTION
    WORKER --> AUDIT
    
    classDef queue fill:#e1f5fe
    classDef worker fill:#f3e5f5
    classDef production fill:#e8f5e8
    classDef parser fill:#fff3e0
    
    class QUEUE queue
    class WORKER worker
    class PRODUCTION production
    class PARSER parser
```

### Data Quality Framework

#### Validation Rules
- **Range Checks**: SOH (0-100%), voltage limits, temperature bounds
- **Consistency Checks**: Temporal ordering, logical relationships
- **Completeness Checks**: Required field validation
- **Anomaly Detection**: Statistical outlier identification

#### Data Cleaning Pipeline
- **Missing Value Imputation**: KNN imputation, median filling
- **Outlier Removal**: IQR method, Z-score filtering
- **Noise Reduction**: Smoothing algorithms, filtering techniques
- **Standardization**: Unit conversion, format normalization

#### Data Lineage Tracking
- **Source Attribution**: Original data source identification
- **Transformation History**: Complete processing audit trail
- **Version Control**: Data version management
- **Impact Analysis**: Downstream effect tracking

---

## Frontend Architecture

### Component Architecture

```mermaid
graph TB
    subgraph "App Shell"
        APP[App Component]
        ROUTER[React Router]
        LAYOUT[Layout Component]
    end
    
    subgraph "Authentication"
        AUTH_CONTEXT[Auth Context]
        PROTECTED[Protected Routes]
        LOGIN[Login Component]
    end
    
    subgraph "Core Pages"
        DASHBOARD[Dashboard]
        VEHICLES[Vehicle Management]
        DATA_UPLOAD[Data Upload]
        MODELS[ML Models]
        PREDICTIONS[Predictions]
    end
    
    subgraph "Shared Components"
        CHARTS[Chart Components]
        TABLES[Data Tables]
        FORMS[Form Components]
        MODALS[Modal Components]
    end
    
    subgraph "Services"
        API_SERVICE[API Service]
        ERROR_HANDLER[Error Handler]
        UTILS[Utility Functions]
    end
    
    APP --> ROUTER
    ROUTER --> LAYOUT
    LAYOUT --> AUTH_CONTEXT
    AUTH_CONTEXT --> PROTECTED
    PROTECTED --> LOGIN
    
    PROTECTED --> DASHBOARD
    PROTECTED --> VEHICLES
    PROTECTED --> DATA_UPLOAD
    PROTECTED --> MODELS
    PROTECTED --> PREDICTIONS
    
    DASHBOARD --> CHARTS
    VEHICLES --> TABLES
    DATA_UPLOAD --> FORMS
    MODELS --> MODALS
    
    CHARTS --> API_SERVICE
    TABLES --> ERROR_HANDLER
    FORMS --> UTILS
    
    classDef authContext fill:#ffcdd2
    classDef apiService fill:#c8e6c9
    classDef charts fill:#bbdefb
    classDef forms fill:#fff3e0
    
    class AUTH_CONTEXT authContext
    class API_SERVICE apiService
    class CHARTS charts
    class FORMS forms
```

### State Management Strategy

#### Context API Usage
- **Authentication State**: User information and token management
- **Application State**: Global application settings and preferences
- **Data State**: Cached API responses and optimistic updates

#### Component Lifecycle Management
- **Mounting**: Data fetching and initialization
- **Updating**: State synchronization and re-rendering optimization
- **Unmounting**: Cleanup and memory management

#### Performance Optimization
- **Lazy Loading**: Code splitting and dynamic imports
- **Memoization**: React.memo and useMemo optimization
- **Virtual Scrolling**: Large dataset rendering optimization
- **Bundle Optimization**: Webpack optimization strategies

---

## Security and Authentication

### Security Architecture

```mermaid
graph TB
    subgraph "External Threats"
        DDOS[DDoS Attacks]
        INJECTION[SQL Injection]
        XSS[Cross-Site Scripting]
        CSRF[Cross-Site Request Forgery]
    end
    
    subgraph "Security Layers"
        WAF[Web Application Firewall]
        RATE_LIMIT[Rate Limiting]
        INPUT_VAL[Input Validation]
        OUTPUT_ENC[Output Encoding]
    end
    
    subgraph "Authentication"
        JWT[JWT Tokens]
        BCRYPT[Password Hashing]
        MFA[Multi-Factor Auth]
        RBAC[Role-Based Access]
    end
    
    subgraph "Data Protection"
        ENCRYPT_TRANSIT[TLS Encryption]
        ENCRYPT_REST[Database Encryption]
        KEY_MGMT[Key Management]
        AUDIT_LOG[Audit Logging]
    end
    
    DDOS --> WAF
    INJECTION --> INPUT_VAL
    XSS --> OUTPUT_ENC
    CSRF --> RATE_LIMIT
    
    WAF --> JWT
    INPUT_VAL --> BCRYPT
    OUTPUT_ENC --> MFA
    RATE_LIMIT --> RBAC
    
    JWT --> ENCRYPT_TRANSIT
    BCRYPT --> ENCRYPT_REST
    MFA --> KEY_MGMT
    RBAC --> AUDIT_LOG
    
    classDef waf fill:#ffcdd2
    classDef jwt fill:#c8e6c9
    classDef encrypt fill:#bbdefb
    classDef validation fill:#f3e5f5
    
    class WAF waf
    class JWT jwt
    class ENCRYPT_TRANSIT encrypt
    class INPUT_VAL validation
```

### Authentication Flow

#### JWT Token Lifecycle
1. **Token Generation**: Upon successful login with configurable expiration
2. **Token Validation**: Middleware verification on each protected request
3. **Token Refresh**: Automatic renewal before expiration
4. **Token Revocation**: Logout and security breach handling

#### Authorization Patterns
- **Resource-Based**: User can only access their own vehicles and models
- **Operation-Based**: Different permissions for read/write/admin operations
- **Hierarchical**: Super-admin > Admin > User permission levels

### Data Privacy Implementation

#### GDPR Compliance
- **Right to Access**: User data export functionality
- **Right to Rectification**: Data correction mechanisms
- **Right to Erasure**: Complete data deletion capabilities
- **Data Portability**: Standardized export formats

#### Encryption Standards
- **Transport Layer**: TLS 1.3 for all client-server communication
- **Storage Layer**: AES-256 for sensitive data at rest
- **Key Management**: Secure key rotation and distribution
- **Certificate Management**: Automated SSL certificate renewal

---

## Deployment and DevOps

### Containerization Strategy

```mermaid
graph TB
    subgraph "Development"
        DEV_FE[Frontend Container]
        DEV_BE[Backend Container]
        DEV_DB[Database Container]
    end
    
    subgraph "Testing"
        TEST_FE[Frontend Tests]
        TEST_BE[Backend Tests]
        TEST_INT[Integration Tests]
    end
    
    subgraph "Production"
        PROD_LB[Load Balancer]
        PROD_FE[Frontend Instances]
        PROD_BE[Backend Instances]
        PROD_DB[Database Cluster]
        PROD_CACHE[Redis Cluster]
    end
    
    subgraph "Monitoring"
        METRICS[Metrics Collection]
        LOGS[Log Aggregation]
        ALERTS[Alert Manager]
    end
    
    DEV_FE --> TEST_FE
    DEV_BE --> TEST_BE
    DEV_DB --> TEST_INT
    
    TEST_FE --> PROD_FE
    TEST_BE --> PROD_BE
    TEST_INT --> PROD_DB
    
    PROD_LB --> PROD_FE
    PROD_LB --> PROD_BE
    PROD_BE --> PROD_DB
    PROD_BE --> PROD_CACHE
    
    PROD_FE --> METRICS
    PROD_BE --> LOGS
    PROD_DB --> ALERTS
    
    classDef development fill:#e3f2fd
    classDef production fill:#e8f5e8
    classDef monitoring fill:#fff3e0
    classDef testing fill:#ffebee
    
    class DEV_FE,DEV_BE,DEV_DB development
    class PROD_FE,PROD_BE,PROD_DB production
    class METRICS,LOGS,ALERTS monitoring
    class TEST_FE,TEST_BE,TEST_INT testing
```

### CI/CD Pipeline

#### Build Process
1. **Source Control**: Git-based version management
2. **Dependency Management**: Automated dependency resolution
3. **Code Quality**: Linting, type checking, security scanning
4. **Testing**: Unit tests, integration tests, end-to-end tests
5. **Build Optimization**: Asset optimization and bundling

#### Deployment Strategy
- **Blue-Green Deployment**: Zero-downtime deployments
- **Rolling Updates**: Gradual instance replacement
- **Canary Releases**: Feature flag controlled rollouts
- **Rollback Mechanisms**: Automated failure detection and reversion

#### Environment Management
- **Development**: Local development with hot reloading
- **Staging**: Production-like environment for final testing
- **Production**: High-availability multi-instance deployment
- **DR Environment**: Disaster recovery with automated failover

---

## Performance Optimization

### Database Performance

#### Query Optimization
- **Index Strategy**: Composite indexes for complex queries
- **Query Analysis**: EXPLAIN plan optimization
- **Connection Pooling**: Efficient connection management
- **Read Replicas**: Distributed read operations

#### Caching Layers
```mermaid
graph LR
    CLIENT[Client Request]
    CDN[CDN Cache]
    APP[Application Cache]
    DB_CACHE[Database Cache]
    DATABASE[Database]
    
    CLIENT --> CDN
    CDN --> APP
    APP --> DB_CACHE
    DB_CACHE --> DATABASE
    
    CDN -.->|Cache Hit| CLIENT
    APP -.->|Memory Hit| CLIENT
    DB_CACHE -.->|Buffer Hit| APP
    
    classDef cdn fill:#e3f2fd
    classDef app fill:#f1f8e9
    classDef dbCache fill:#fff3e0
    classDef database fill:#ffebee
    
    class CDN cdn
    class APP app
    class DB_CACHE dbCache
    class DATABASE database
```

### Application Performance

#### Backend Optimization
- **Asynchronous Processing**: Non-blocking I/O operations
- **Request Batching**: Multiple operations per request
- **Response Compression**: Gzip compression for large payloads
- **Memory Management**: Efficient memory usage patterns

#### Frontend Optimization
- **Code Splitting**: Lazy loading of components
- **Tree Shaking**: Unused code elimination
- **Image Optimization**: WebP format and responsive images
- **Service Worker**: Offline functionality and caching

#### ML Model Performance
- **Model Quantization**: Reduced precision for faster inference
- **Batch Prediction**: Multiple predictions per request
- **Model Caching**: In-memory model storage
- **Parallel Processing**: Multi-threaded training and prediction

---

## Monitoring and Observability

### Monitoring Stack

```mermaid
graph TB
    subgraph "Data Collection"
        APP_METRICS[Application Metrics]
        SYS_METRICS[System Metrics]
        LOG_DATA[Log Data]
        TRACE_DATA[Trace Data]
    end
    
    subgraph "Processing"
        AGGREGATOR[Data Aggregator]
        PROCESSOR[Stream Processor]
        ENRICHER[Data Enricher]
    end
    
    subgraph "Storage"
        TSDB[Time Series DB]
        LOG_STORE[Log Storage]
        TRACE_STORE[Trace Storage]
    end
    
    subgraph "Visualization"
        DASHBOARD[Monitoring Dashboard]
        ALERTS[Alert System]
        REPORTS[Automated Reports]
    end
    
    APP_METRICS --> AGGREGATOR
    SYS_METRICS --> PROCESSOR
    LOG_DATA --> ENRICHER
    TRACE_DATA --> PROCESSOR
    
    AGGREGATOR --> TSDB
    PROCESSOR --> LOG_STORE
    ENRICHER --> TRACE_STORE
    
    TSDB --> DASHBOARD
    LOG_STORE --> ALERTS
    TRACE_STORE --> REPORTS
    
    classDef tsdb fill:#e3f2fd
    classDef dashboard fill:#e8f5e8
    classDef alerts fill:#ffcdd2
    classDef processing fill:#f3e5f5
    
    class TSDB tsdb
    class DASHBOARD dashboard
    class ALERTS alerts
    class AGGREGATOR,PROCESSOR,ENRICHER processing
```

### Key Performance Indicators

#### System Metrics
- **Response Time**: API endpoint latency (95th percentile)
- **Throughput**: Requests per second capacity
- **Error Rate**: 4xx/5xx response percentage
- **Availability**: System uptime percentage

#### Business Metrics
- **Model Accuracy**: Prediction accuracy trends
- **User Engagement**: Active user metrics
- **Data Quality**: Data completeness and validity
- **Processing Efficiency**: ML training and prediction times

#### Resource Utilization
- **CPU Usage**: Server resource consumption
- **Memory Usage**: Application memory footprint
- **Storage Usage**: Database growth trends
- **Network I/O**: Bandwidth utilization patterns

### Alerting Strategy

#### Alert Classifications
- **Critical**: System down, data loss, security breaches
- **Warning**: Performance degradation, high error rates
- **Info**: Deployment events, configuration changes

#### Alert Routing
- **On-Call Rotation**: Automated escalation procedures
- **Channel Integration**: Slack, email, SMS notifications
- **Incident Management**: Automated ticket creation
- **Post-Mortem**: Automated incident documentation

---

## Technical Specifications Summary

### Technology Stack Overview

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Frontend** | React 18, TypeScript | Modern UI development |
| **Backend** | FastAPI, Python 3.11 | High-performance API |
| **Database** | PostgreSQL 15 | ACID-compliant data storage |
| **Cache** | Redis 7 | Session and data caching |
| **ML Framework** | scikit-learn, TensorFlow | Machine learning algorithms |
| **Containerization** | Docker, Docker Compose | Environment consistency |
| **Web Server** | NGINX | Load balancing and SSL |
| **Monitoring** | Prometheus, Grafana | System observability |

### Scalability Specifications

- **Horizontal Scaling**: Auto-scaling groups with load balancers
- **Database Sharding**: Partitioned data across multiple instances
- **Microservice Architecture**: Independent service scaling
- **CDN Integration**: Global content distribution
- **Multi-Region Deployment**: Geographic redundancy support

### Performance Benchmarks

- **API Response Time**: < 100ms for 95% of requests
- **Model Training**: < 10 minutes for complex models
- **Concurrent Users**: 10,000+ simultaneous connections
- **Data Throughput**: 1GB+ data processing per minute
- **Prediction Latency**: < 50ms for individual predictions

---

## Troubleshooting GitHub Mermaid Issues

### Common Problems and Solutions

#### Problem: Diagrams not rendering in GitHub
**Cause**: GitHub has limited Mermaid support and certain syntax elements cause parsing failures.

**Solutions**:
1. **Use basic syntax**: Avoid complex styling and emojis
2. **Test locally**: Use Mermaid Live Editor before committing
3. **Alternative formats**: Consider using PNG images for complex diagrams
4. **Simplified versions**: Create GitHub-compatible simplified versions

#### Problem: Styling not applied
**Cause**: GitHub strips custom CSS and advanced styling.

**Solution**: Use basic `classDef` declarations instead of inline styles.

#### Problem: Large diagrams not displaying
**Cause**: GitHub has size limits for Mermaid rendering.

**Solution**: Break complex diagrams into smaller, focused diagrams.

This technical wiki provides comprehensive documentation of the EV Battery Health Predictor system architecture, enabling development teams, system administrators, and technical stakeholders to understand, maintain, and extend the platform effectively.