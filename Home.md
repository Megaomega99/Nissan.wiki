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
    subgraph Client["🖥️ Client Layer"]
        WEB["🌐 Web Browser"]
        MOBILE["📱 Mobile App"]
        API_CLIENT["🔗 API Clients"]
    end
    
    subgraph LoadBalancer["⚖️ Load Balancer"]
        LB["🔀 NGINX Load Balancer"]
    end
    
    subgraph Application["🏗️ Application Layer"]
        FRONTEND["⚛️ React Frontend"]
        BACKEND["🚀 FastAPI Backend"]
    end
    
    subgraph Processing["🧠 Data Processing"]
        ML_ENGINE["🤖 ML Processing Engine"]
        DATA_VALIDATOR["✅ Data Validation Service"]
        FEATURE_ENG["🔧 Feature Engineering"]
    end
    
    subgraph Storage["💾 Storage Layer"]
        POSTGRES["🐘 PostgreSQL"]
        REDIS["⚡ Redis Cache"]
        FILE_STORAGE["📁 File Storage"]
    end
    
    subgraph External["🔌 External Services"]
        OBD["🚗 OBD-II Systems"]
        CAN["🔗 CAN Bus"]
        BMS["🔋 Battery Management Systems"]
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
    
    style ML_ENGINE fill:#e1f5fe,stroke:#01579b,stroke-width:3px
    style POSTGRES fill:#f3e5f5,stroke:#4a148c,stroke-width:3px
    style REDIS fill:#ffebee,stroke:#b71c1c,stroke-width:3px
    style BACKEND fill:#e8f5e8,stroke:#1b5e20,stroke-width:3px
    style FRONTEND fill:#fff3e0,stroke:#e65100,stroke-width:3px
    style LB fill:#f1f8e9,stroke:#33691e,stroke-width:3px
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
<h3>Entity Relationship Diagram</h3>
<pre><code class="language-mermaid">erDiagram
    USERS {
        int id PK "🔑 Primary Key"
        string username UK "👤 Unique Username"
        string email UK "📧 Unique Email"
        string hashed_password "🔒 Encrypted Password"
        string first_name "👨‍💼 First Name"
        string last_name "👨‍💼 Last Name"
        boolean is_active "✅ Account Status"
        datetime created_at "📅 Creation Date"
        datetime updated_at "🔄 Last Update"
    }
    
    VEHICLES {
        int id PK "🔑 Primary Key"
        int user_id FK "👤 Owner Reference"
        string name "🚗 Vehicle Name"
        string make "🏭 Manufacturer"
        string model "🚙 Model Name"
        int year "📅 Year"
        float battery_capacity "🔋 kWh Capacity"
        string battery_type "⚡ Battery Chemistry"
        datetime created_at "📅 Creation Date"
        datetime updated_at "🔄 Last Update"
    end
    
    BATTERY_DATA {
        int id PK "🔑 Primary Key"
        int vehicle_id FK "🚗 Vehicle Reference"
        float state_of_health "💚 SOH Percentage"
        float state_of_charge "🔋 SOC Percentage"
        float voltage "⚡ Volts"
        float current "🌊 Amperes"
        float temperature "🌡️ Celsius"
        int cycle_count "🔄 Charge Cycles"
        float capacity_fade "📉 Degradation %"
        float internal_resistance "⚡ Ohms"
        datetime measurement_timestamp "⏰ Measurement Time"
        string data_source "📊 Data Origin"
        datetime created_at "📅 Creation Date"
    }
    
    ML_MODELS {
        int id PK "🔑 Primary Key"
        int user_id FK "👤 Creator Reference"
        int vehicle_id FK "🚗 Target Vehicle"
        string name "🤖 Model Name"
        string model_type "🧠 Algorithm Type"
        string description "📝 Description"
        json parameters "⚙️ Configuration"
        boolean is_trained "🎯 Training Status"
        float training_score "📈 Training R²"
        float validation_score "✅ Validation R²"
        float test_score "🎯 Test R²"
        string model_file_path "💾 File Location"
        json feature_columns "📊 Input Features"
        string target_column "🎯 Target Variable"
        datetime created_at "📅 Creation Date"
        datetime updated_at "🔄 Last Update"
        datetime last_trained_at "🏋️ Last Training"
    }
    
    PREDICTIONS {
        int id PK "🔑 Primary Key"
        int model_id FK "🤖 Model Reference"
        json input_data "📊 Input Features"
        float predicted_soh "🔮 Predicted SOH"
        json confidence_interval "📊 Uncertainty Range"
        datetime estimated_failure_date "⚠️ Failure Date"
        float failure_probability "🎲 Failure Risk"
        datetime prediction_timestamp "⏰ Prediction Time"
        string prediction_type "📋 Prediction Category"
    }
    
    USERS ||--o{ VEHICLES : "👤 owns 🚗"
    USERS ||--o{ ML_MODELS : "👤 creates 🤖"
    VEHICLES ||--o{ BATTERY_DATA : "🚗 generates 📊"
    VEHICLES ||--o{ ML_MODELS : "🚗 trains_on 🤖"
    ML_MODELS ||--o{ PREDICTIONS : "🤖 produces 🔮"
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
    subgraph Ingestion["📥 Data Ingestion Pipeline"]
        RAW["📊 Raw Battery Data&lt;br/&gt;• CSV Files&lt;br/&gt;• Excel Files&lt;br/&gt;• API Streams"]
        VALIDATE["✅ Data Validation&lt;br/&gt;• Schema Check&lt;br/&gt;• Range Validation&lt;br/&gt;• Type Conversion"]
        CLEAN["🧹 Data Cleaning&lt;br/&gt;• Missing Values&lt;br/&gt;• Outlier Removal&lt;br/&gt;• Noise Reduction"]
    end
    
    subgraph Engineering["🔧 Feature Engineering Pipeline"]
        EXTRACT["🎯 Feature Extraction&lt;br/&gt;• SOH, SOC, Voltage&lt;br/&gt;• Temperature, Current&lt;br/&gt;• Cycle Count"]
        TRANSFORM["⚙️ Feature Transformation&lt;br/&gt;• Power = V × I&lt;br/&gt;• Temp² = T²&lt;br/&gt;• Log Cycles"]
        SELECT["🎨 Feature Selection&lt;br/&gt;• Correlation Analysis&lt;br/&gt;• Importance Ranking&lt;br/&gt;• Dimensionality Reduction"]
    end
    
    subgraph Training["🎓 Model Training Pipeline"]
        SPLIT["🔀 Train/Test Split&lt;br/&gt;• Temporal Split&lt;br/&gt;• Stratified Sampling&lt;br/&gt;• 80/20 Ratio"]
        TRAIN["🏋️ Model Training&lt;br/&gt;• Algorithm Selection&lt;br/&gt;• Hyperparameter Tuning&lt;br/&gt;• Cross Validation"]
        VALIDATE_MODEL["📊 Model Validation&lt;br/&gt;• R² Score&lt;br/&gt;• RMSE, MAE&lt;br/&gt;• Confusion Matrix"]
        PERSIST["💾 Model Persistence&lt;br/&gt;• Model Serialization&lt;br/&gt;• Version Control&lt;br/&gt;• Metadata Storage"]
    end
    
    subgraph Prediction["🔮 Prediction Pipeline"]
        LOAD["📂 Model Loading&lt;br/&gt;• Deserialization&lt;br/&gt;• Memory Optimization&lt;br/&gt;• Cache Management"]
        PREDICT["🎯 Prediction Generation&lt;br/&gt;• Real-time Inference&lt;br/&gt;• Batch Processing&lt;br/&gt;• Uncertainty Quantification"]
        POSTPROCESS["✨ Post Processing&lt;br/&gt;• Result Validation&lt;br/&gt;• Format Conversion&lt;br/&gt;• Confidence Intervals"]
        STORE["💾 Result Storage&lt;br/&gt;• Database Insert&lt;br/&gt;• Audit Trail&lt;br/&gt;• Performance Metrics"]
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
    
    style RAW fill:#e3f2fd,stroke:#0277bd,stroke-width:3px
    style TRAIN fill:#e8f5e8,stroke:#2e7d32,stroke-width:3px
    style PREDICT fill:#fff3e0,stroke:#f57c00,stroke-width:3px
    style VALIDATE fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    style STORE fill:#ffebee,stroke:#c62828,stroke-width:3px
</code></pre>
<h3>Algorithm Selection Framework</h3>
<h4>Model Categories and Use Cases</h4>
<pre><code class="language-mermaid">mindmap
  root((🧠 ML Algorithms&lt;br/&gt;Battery Health Prediction))
    🔬 Classical Models
      📊 Linear Regression
        ⚡ Simple trends
        🚀 Fast training
        📈 Interpretable results
        🎯 Baseline model
      📈 Polynomial Regression
        🌊 Non-linear patterns
        📐 Curve fitting
        ⚖️ Medium complexity
        🔄 Feature expansion
      🌳 Random Forest
        🛡️ Robust to noise
        🔍 Feature importance
        🏗️ Ensemble method
        📊 Overfitting resistance
    🚀 Advanced Models
      🎯 Support Vector Machine
        🧩 Complex boundaries
        🔧 Kernel methods
        📏 High dimensional data
        ⚡ Memory efficient
      🕸️ Neural Networks MLP
        🌊 Non-linear approximation
        🔍 Hidden patterns
        🎯 Universal approximators
        🔄 Backpropagation
    ⏰ Time Series Models
      🧠 LSTM Networks
        💾 Long-term dependencies
        📊 Sequential patterns
        🔄 Memory mechanisms
        🎯 Gradient flow control
      ⚡ GRU Networks
        🚀 Efficient training
        📐 Simplified architecture
        🎯 Gradient optimization
        ⚖️ Parameter efficiency
      🔻 Perceptron
        📊 Baseline comparison
        🎯 Simple classification
        📏 Linear separation
        🚀 Fast computation
</code></pre>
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
    subgraph Gateway["🚪 API Gateway Layer"]
        GATEWAY["🌐 API Gateway&lt;br/&gt;• Request Routing&lt;br/&gt;• Load Balancing&lt;br/&gt;• SSL Termination"]
        AUTH["🔐 Authentication Middleware&lt;br/&gt;• JWT Validation&lt;br/&gt;• Token Refresh&lt;br/&gt;• Session Management"]
        RATE["⚡ Rate Limiting&lt;br/&gt;• Request Throttling&lt;br/&gt;• DDoS Protection&lt;br/&gt;• Fair Usage Policy"]
        LOG["📝 Request Logging&lt;br/&gt;• Access Logs&lt;br/&gt;• Performance Metrics&lt;br/&gt;• Error Tracking"]
    end
    
    subgraph CoreServices["🏗️ Core Services"]
        AUTH_SVC["🔑 Authentication Service&lt;br/&gt;• User Login/Logout&lt;br/&gt;• Token Generation&lt;br/&gt;• Password Management"]
        USER_SVC["👤 User Management Service&lt;br/&gt;• Profile Management&lt;br/&gt;• Role Assignment&lt;br/&gt;• User Preferences"]
        VEHICLE_SVC["🚗 Vehicle Management Service&lt;br/&gt;• Fleet Management&lt;br/&gt;• Vehicle Registration&lt;br/&gt;• Metadata Storage"]
        DATA_SVC["📊 Battery Data Service&lt;br/&gt;• Data Ingestion&lt;br/&gt;• Validation Pipeline&lt;br/&gt;• Historical Storage"]
        MODEL_SVC["🤖 ML Model Service&lt;br/&gt;• Training Pipeline&lt;br/&gt;• Model Versioning&lt;br/&gt;• Inference Engine"]
        PRED_SVC["🔮 Prediction Service&lt;br/&gt;• Real-time Predictions&lt;br/&gt;• Batch Processing&lt;br/&gt;• Result Analysis"]
    end
    
    subgraph Supporting["🔧 Supporting Services"]
        FILE_SVC["📁 File Upload Service&lt;br/&gt;• CSV/Excel Processing&lt;br/&gt;• Format Validation&lt;br/&gt;• Storage Management"]
        NOTIF_SVC["🔔 Notification Service&lt;br/&gt;• Email Alerts&lt;br/&gt;• Push Notifications&lt;br/&gt;• Event Triggers"]
        AUDIT_SVC["📋 Audit Service&lt;br/&gt;• Activity Logging&lt;br/&gt;• Compliance Tracking&lt;br/&gt;• Security Events"]
        CACHE_SVC["⚡ Caching Service&lt;br/&gt;• Redis Management&lt;br/&gt;• Cache Invalidation&lt;br/&gt;• Performance Optimization"]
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
    
    style AUTH_SVC fill:#ffcdd2,stroke:#c62828,stroke-width:3px
    style MODEL_SVC fill:#c8e6c9,stroke:#2e7d32,stroke-width:3px
    style PRED_SVC fill:#bbdefb,stroke:#1565c0,stroke-width:3px
    style GATEWAY fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    style FILE_SVC fill:#fff3e0,stroke:#e65100,stroke-width:3px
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
    participant C as 🖥️ Client&lt;br/&gt;Web/Mobile App
    participant G as 🚪 API Gateway&lt;br/&gt;NGINX Load Balancer
    participant A as 🔐 Auth Service&lt;br/&gt;JWT Management
    participant R as 🏗️ Resource Service&lt;br/&gt;Business Logic
    participant D as 🐘 Database&lt;br/&gt;PostgreSQL
    
    Note over C,D: 🔄 Authentication &amp; Authorization Flow
    
    C-&gt;&gt;+G: 1️⃣ Request with JWT Token&lt;br/&gt;Authorization: Bearer &lt;token&gt;
    Note right of C: User sends authenticated request
    
    G-&gt;&gt;+A: 2️⃣ Validate Token&lt;br/&gt;Extract claims &amp; verify signature
    Note right of G: Gateway forwards token for validation
    
    A-&gt;&gt;+D: 3️⃣ Verify User &amp; Permissions&lt;br/&gt;SELECT user, roles FROM users
    Note right of A: Check user exists and is active
    
    D--&gt;&gt;-A: 4️⃣ User Info &amp; Roles&lt;br/&gt;{ id, username, roles, permissions }
    Note left of D: Return user data and authorization info
    
    A--&gt;&gt;-G: 5️⃣ Validation Result&lt;br/&gt;✅ Valid or ❌ Invalid
    Note left of A: Return validation status with user context
    
    alt Token Valid ✅
        G-&gt;&gt;+R: 6️⃣ Authorized Request&lt;br/&gt;With user context
        Note right of G: Forward request with user information
        
        R-&gt;&gt;+D: 7️⃣ Execute Business Logic&lt;br/&gt;Resource-specific operations
        Note right of R: Perform authorized operations
        
        D--&gt;&gt;-R: 8️⃣ Query Results&lt;br/&gt;Filtered by user permissions
        Note left of D: Return user-scoped data
        
        R--&gt;&gt;-G: 9️⃣ Response Data&lt;br/&gt;JSON formatted response
        Note left of R: Return processed business data
        
        G--&gt;&gt;-C: 🔟 Final Response&lt;br/&gt;HTTP 200 + Data
        Note left of G: Send successful response to client
    else Token Invalid ❌
        A--&gt;&gt;G: ❌ Unauthorized
        G--&gt;&gt;C: 🚫 HTTP 401 Unauthorized&lt;br/&gt;{ error: "Invalid token" }
        Note left of G: Reject request and return error
    end
    
    Note over C,D: 🔒 Security: All communications over HTTPS/TLS
</code></pre>
<hr>
<h2>Data Processing Pipeline</h2>
<h3>Data Ingestion Architecture</h3>
<pre><code class="language-mermaid">flowchart LR
    subgraph Sources["📊 Data Sources"]
        CSV["📄 CSV Files&lt;br/&gt;• Comma separated&lt;br/&gt;• UTF-8 encoding&lt;br/&gt;• Header validation"]
        EXCEL["📊 Excel Files&lt;br/&gt;• .xlsx format&lt;br/&gt;• Multi-sheet support&lt;br/&gt;• Formula extraction"]
        API["🔌 External APIs&lt;br/&gt;• REST endpoints&lt;br/&gt;• WebSocket streams&lt;br/&gt;• OAuth authentication"]
        STREAM["🌊 Real-time Streams&lt;br/&gt;• MQTT protocol&lt;br/&gt;• Apache Kafka&lt;br/&gt;• Message queuing"]
    end
    
    subgraph Ingestion["🔄 Ingestion Layer"]
        PARSER["🧩 File Parsers&lt;br/&gt;• pandas read_csv&lt;br/&gt;• openpyxl library&lt;br/&gt;• Error handling"]
        VALIDATOR["✅ Schema Validators&lt;br/&gt;• Pydantic models&lt;br/&gt;• Type checking&lt;br/&gt;• Range validation"]
        TRANSFORMER["⚙️ Data Transformers&lt;br/&gt;• Column mapping&lt;br/&gt;• Unit conversion&lt;br/&gt;• Standardization"]
    end
    
    subgraph Processing["⚡ Processing Queue"]
        QUEUE["📬 Message Queue&lt;br/&gt;• Redis pub/sub&lt;br/&gt;• Task priority&lt;br/&gt;• Dead letter queue"]
        WORKER["👷 Background Workers&lt;br/&gt;• Celery workers&lt;br/&gt;• Distributed processing&lt;br/&gt;• Auto-scaling"]
        MONITOR["👁️ Process Monitor&lt;br/&gt;• Task status&lt;br/&gt;• Progress tracking&lt;br/&gt;• Error alerting"]
    end
    
    subgraph Storage["💾 Storage"]
        STAGING["🏗️ Staging Tables&lt;br/&gt;• Temporary storage&lt;br/&gt;• Data validation&lt;br/&gt;• Pre-processing"]
        PRODUCTION["🏭 Production Tables&lt;br/&gt;• Normalized schema&lt;br/&gt;• Indexed columns&lt;br/&gt;• Partitioned data"]
        AUDIT["📋 Audit Logs&lt;br/&gt;• Change tracking&lt;br/&gt;• Data lineage&lt;br/&gt;• Compliance records"]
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
    
    style QUEUE fill:#e1f5fe,stroke:#0277bd,stroke-width:3px
    style WORKER fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    style PRODUCTION fill:#e8f5e8,stroke:#2e7d32,stroke-width:3px
    style PARSER fill:#fff3e0,stroke:#f57c00,stroke-width:3px
    style VALIDATOR fill:#ffebee,stroke:#c62828,stroke-width:3px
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
    subgraph Shell["🏠 App Shell Architecture"]
        APP["⚛️ App Component&lt;br/&gt;• Root component&lt;br/&gt;• Provider setup&lt;br/&gt;• Global error boundary"]
        ROUTER["🛣️ React Router&lt;br/&gt;• Route definitions&lt;br/&gt;• Navigation guards&lt;br/&gt;• Dynamic imports"]
        LAYOUT["🖼️ Layout Component&lt;br/&gt;• Sidebar navigation&lt;br/&gt;• Header/Footer&lt;br/&gt;• Responsive design"]
    end
    
    subgraph Authentication["🔐 Authentication Layer"]
        AUTH_CONTEXT["🎭 Auth Context&lt;br/&gt;• User state management&lt;br/&gt;• Token handling&lt;br/&gt;• Login/Logout logic"]
        PROTECTED["🛡️ Protected Routes&lt;br/&gt;• Route guards&lt;br/&gt;• Permission checks&lt;br/&gt;• Redirect logic"]
        LOGIN["🔑 Login Component&lt;br/&gt;• Form validation&lt;br/&gt;• JWT storage&lt;br/&gt;• Error handling"]
    end
    
    subgraph Pages["📄 Core Pages"]
        DASHBOARD["📊 Dashboard&lt;br/&gt;• KPI overview&lt;br/&gt;• Chart widgets&lt;br/&gt;• Real-time data"]
        VEHICLES["🚗 Vehicle Management&lt;br/&gt;• CRUD operations&lt;br/&gt;• Fleet overview&lt;br/&gt;• Detail views"]
        DATA_UPLOAD["📤 Data Upload&lt;br/&gt;• File processing&lt;br/&gt;• Progress tracking&lt;br/&gt;• Validation feedback"]
        MODELS["🤖 ML Models&lt;br/&gt;• Training interface&lt;br/&gt;• Performance metrics&lt;br/&gt;• Model comparison"]
        PREDICTIONS["🔮 Predictions&lt;br/&gt;• Forecast visualization&lt;br/&gt;• Threshold analysis&lt;br/&gt;• Export capabilities"]
    end
    
    subgraph Components["🧩 Shared Components"]
        CHARTS["📈 Chart Components&lt;br/&gt;• Recharts integration&lt;br/&gt;• Interactive plotting&lt;br/&gt;• Data visualization"]
        TABLES["📋 Data Tables&lt;br/&gt;• Ant Design tables&lt;br/&gt;• Sorting/Filtering&lt;br/&gt;• Pagination"]
        FORMS["📝 Form Components&lt;br/&gt;• Validation logic&lt;br/&gt;• Field components&lt;br/&gt;• Error handling"]
        MODALS["🪟 Modal Components&lt;br/&gt;• Overlay management&lt;br/&gt;• Form dialogs&lt;br/&gt;• Confirmation alerts"]
    end
    
    subgraph Services["🔧 Services Layer"]
        API_SERVICE["🌐 API Service&lt;br/&gt;• Axios configuration&lt;br/&gt;• Request interceptors&lt;br/&gt;• Error handling"]
        ERROR_HANDLER["⚠️ Error Handler&lt;br/&gt;• Global error boundary&lt;br/&gt;• User notifications&lt;br/&gt;• Logging service"]
        UTILS["🛠️ Utility Functions&lt;br/&gt;• Date formatting&lt;br/&gt;• Data transformation&lt;br/&gt;• Helper methods"]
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
    
    style AUTH_CONTEXT fill:#ffcdd2,stroke:#c62828,stroke-width:3px
    style API_SERVICE fill:#c8e6c9,stroke:#2e7d32,stroke-width:3px
    style CHARTS fill:#bbdefb,stroke:#1565c0,stroke-width:3px
    style DASHBOARD fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    style FORMS fill:#fff3e0,stroke:#f57c00,stroke-width:3px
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
    subgraph Threats["🚨 External Threat Vectors"]
        DDOS["💥 DDoS Attacks&lt;br/&gt;• Volumetric attacks&lt;br/&gt;• Protocol attacks&lt;br/&gt;• Application layer"]
        INJECTION["💉 SQL Injection&lt;br/&gt;• Union-based&lt;br/&gt;• Boolean-based&lt;br/&gt;• Time-based blind"]
        XSS["🕷️ Cross-Site Scripting&lt;br/&gt;• Stored XSS&lt;br/&gt;• Reflected XSS&lt;br/&gt;• DOM-based XSS"]
        CSRF["🔄 Cross-Site Request Forgery&lt;br/&gt;• State-changing requests&lt;br/&gt;• Token bypass&lt;br/&gt;• Same-origin bypass"]
    end
    
    subgraph Defense["🛡️ Security Defense Layers"]
        WAF["🔥 Web Application Firewall&lt;br/&gt;• OWASP rule sets&lt;br/&gt;• Custom signatures&lt;br/&gt;• Geo-blocking"]
        RATE_LIMIT["⏱️ Rate Limiting&lt;br/&gt;• Sliding window&lt;br/&gt;• Token bucket&lt;br/&gt;• Per-user limits"]
        INPUT_VAL["✅ Input Validation&lt;br/&gt;• Pydantic schemas&lt;br/&gt;• Sanitization&lt;br/&gt;• Type checking"]
        OUTPUT_ENC["🔐 Output Encoding&lt;br/&gt;• HTML encoding&lt;br/&gt;• URL encoding&lt;br/&gt;• JSON escaping"]
    end
    
    subgraph Authentication["🔑 Authentication &amp; Authorization"]
        JWT["🎟️ JWT Tokens&lt;br/&gt;• HS256 algorithm&lt;br/&gt;• Expiration handling&lt;br/&gt;• Refresh mechanism"]
        BCRYPT["🔒 Password Hashing&lt;br/&gt;• bcrypt algorithm&lt;br/&gt;• Salt generation&lt;br/&gt;• Cost factor 12"]
        MFA["🔐 Multi-Factor Auth&lt;br/&gt;• TOTP support&lt;br/&gt;• SMS backup&lt;br/&gt;• Recovery codes"]
        RBAC["👥 Role-Based Access&lt;br/&gt;• Hierarchical roles&lt;br/&gt;• Resource permissions&lt;br/&gt;• Policy engine"]
    end
    
    subgraph Protection["🛡️ Data Protection"]
        ENCRYPT_TRANSIT["🔒 TLS Encryption&lt;br/&gt;• TLS 1.3 protocol&lt;br/&gt;• Perfect forward secrecy&lt;br/&gt;• HSTS headers"]
        ENCRYPT_REST["💾 Database Encryption&lt;br/&gt;• AES-256 encryption&lt;br/&gt;• Field-level encryption&lt;br/&gt;• Key rotation"]
        KEY_MGMT["🗝️ Key Management&lt;br/&gt;• HSM integration&lt;br/&gt;• Key derivation&lt;br/&gt;• Secure storage"]
        AUDIT_LOG["📝 Audit Logging&lt;br/&gt;• Immutable logs&lt;br/&gt;• Digital signatures&lt;br/&gt;• SIEM integration"]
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
    
    style WAF fill:#ffcdd2,stroke:#c62828,stroke-width:4px
    style JWT fill:#c8e6c9,stroke:#2e7d32,stroke-width:4px
    style ENCRYPT_TRANSIT fill:#bbdefb,stroke:#1565c0,stroke-width:4px
    style INPUT_VAL fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    style AUDIT_LOG fill:#fff3e0,stroke:#f57c00,stroke-width:3px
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
    subgraph Development["🛠️ Development Environment"]
        DEV_FE["⚛️ Frontend Container&lt;br/&gt;• Hot reload enabled&lt;br/&gt;• Source maps&lt;br/&gt;• Dev server on :3000"]
        DEV_BE["🚀 Backend Container&lt;br/&gt;• Auto-restart on changes&lt;br/&gt;• Debug mode enabled&lt;br/&gt;• API server on :8000"]
        DEV_DB["🐘 Database Container&lt;br/&gt;• PostgreSQL 15&lt;br/&gt;• Development data&lt;br/&gt;• Exposed port :5432"]
    end
    
    subgraph Testing["🧪 Testing Pipeline"]
        TEST_FE["🎯 Frontend Tests&lt;br/&gt;• Jest unit tests&lt;br/&gt;• React Testing Library&lt;br/&gt;• Cypress E2E tests"]
        TEST_BE["✅ Backend Tests&lt;br/&gt;• PyTest framework&lt;br/&gt;• Coverage reporting&lt;br/&gt;• Integration tests"]
        TEST_INT["🔗 Integration Tests&lt;br/&gt;• API contract testing&lt;br/&gt;• Database migrations&lt;br/&gt;• End-to-end workflows"]
    end
    
    subgraph Production["🏭 Production Environment"]
        PROD_LB["⚖️ Load Balancer&lt;br/&gt;• NGINX proxy&lt;br/&gt;• SSL termination&lt;br/&gt;• Health checks"]
        PROD_FE["🌐 Frontend Instances&lt;br/&gt;• Static file serving&lt;br/&gt;• CDN integration&lt;br/&gt;• Gzip compression"]
        PROD_BE["⚡ Backend Instances&lt;br/&gt;• Gunicorn WSGI&lt;br/&gt;• Auto-scaling&lt;br/&gt;• Process monitoring"]
        PROD_DB["🗄️ Database Cluster&lt;br/&gt;• Master-slave replication&lt;br/&gt;• Automated backups&lt;br/&gt;• Connection pooling"]
        PROD_CACHE["🚀 Redis Cluster&lt;br/&gt;• Session storage&lt;br/&gt;• Query caching&lt;br/&gt;• Pub/sub messaging"]
    end
    
    subgraph Monitoring["📊 Monitoring &amp; Observability"]
        METRICS["📈 Metrics Collection&lt;br/&gt;• Prometheus scraping&lt;br/&gt;• Custom metrics&lt;br/&gt;• Business KPIs"]
        LOGS["📝 Log Aggregation&lt;br/&gt;• Centralized logging&lt;br/&gt;• Log rotation&lt;br/&gt;• Search capabilities"]
        ALERTS["🚨 Alert Manager&lt;br/&gt;• PagerDuty integration&lt;br/&gt;• Escalation policies&lt;br/&gt;• Incident response"]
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
    
    style DEV_FE fill:#e3f2fd,stroke:#0277bd,stroke-width:3px
    style PROD_FE fill:#e8f5e8,stroke:#2e7d32,stroke-width:3px
    style METRICS fill:#fff3e0,stroke:#f57c00,stroke-width:3px
    style PROD_LB fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    style TEST_FE fill:#ffebee,stroke:#c62828,stroke-width:3px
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
<pre><code class="language-mermaid">flowchart LR
    CLIENT["🖥️ Client Request&lt;br/&gt;• User interaction&lt;br/&gt;• API call&lt;br/&gt;• Resource request"]
    
    CDN["🌐 CDN Cache&lt;br/&gt;• Global edge locations&lt;br/&gt;• Static asset caching&lt;br/&gt;• Geographic distribution&lt;br/&gt;• 99.9% cache hit ratio"]
    
    APP["⚡ Application Cache&lt;br/&gt;• Redis in-memory storage&lt;br/&gt;• Query result caching&lt;br/&gt;• Session management&lt;br/&gt;• TTL-based expiration"]
    
    DB_CACHE["💾 Database Cache&lt;br/&gt;• PostgreSQL buffer pool&lt;br/&gt;• Query plan caching&lt;br/&gt;• Connection pooling&lt;br/&gt;• Prepared statements"]
    
    DATABASE["🐘 Production Database&lt;br/&gt;• Master-slave replication&lt;br/&gt;• Read replicas&lt;br/&gt;• Automated partitioning&lt;br/&gt;• Index optimization"]
    
    CLIENT --&gt; CDN
    CDN --&gt; APP
    APP --&gt; DB_CACHE
    DB_CACHE --&gt; DATABASE
    
    CDN -.-&gt;|"⚡ Cache Hit&lt;br/&gt;~10ms response"| CLIENT
    APP -.-&gt;|"🚀 Memory Hit&lt;br/&gt;~50ms response"| CLIENT
    DB_CACHE -.-&gt;|"💽 Buffer Hit&lt;br/&gt;~100ms response"| APP
    
    style CDN fill:#e3f2fd,stroke:#0277bd,stroke-width:4px
    style APP fill:#f1f8e9,stroke:#388e3c,stroke-width:4px
    style DB_CACHE fill:#fff3e0,stroke:#f57c00,stroke-width:4px
    style DATABASE fill:#ffebee,stroke:#d32f2f,stroke-width:3px
    style CLIENT fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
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
    subgraph Collection["📊 Data Collection Layer"]
        APP_METRICS["📱 Application Metrics&lt;br/&gt;• Response times&lt;br/&gt;• Error rates&lt;br/&gt;• Request throughput&lt;br/&gt;• Custom business metrics"]
        SYS_METRICS["💻 System Metrics&lt;br/&gt;• CPU utilization&lt;br/&gt;• Memory consumption&lt;br/&gt;• Disk I/O operations&lt;br/&gt;• Network bandwidth"]
        LOG_DATA["📝 Log Data&lt;br/&gt;• Application logs&lt;br/&gt;• Access logs&lt;br/&gt;• Error logs&lt;br/&gt;• Security events"]
        TRACE_DATA["🔍 Trace Data&lt;br/&gt;• Distributed tracing&lt;br/&gt;• Request correlation&lt;br/&gt;• Performance profiling&lt;br/&gt;• Dependency mapping"]
    end
    
    subgraph Processing["⚙️ Data Processing Layer"]
        AGGREGATOR["📊 Data Aggregator&lt;br/&gt;• Metric aggregation&lt;br/&gt;• Time-series processing&lt;br/&gt;• Statistical calculations&lt;br/&gt;• Anomaly detection"]
        PROCESSOR["🔄 Stream Processor&lt;br/&gt;• Real-time processing&lt;br/&gt;• Event correlation&lt;br/&gt;• Pattern recognition&lt;br/&gt;• Alert triggering"]
        ENRICHER["✨ Data Enricher&lt;br/&gt;• Context addition&lt;br/&gt;• Metadata tagging&lt;br/&gt;• Geographic mapping&lt;br/&gt;• User correlation"]
    end
    
    subgraph Storage["💾 Storage Layer"]
        TSDB["⏰ Time Series DB&lt;br/&gt;• InfluxDB/Prometheus&lt;br/&gt;• High-frequency data&lt;br/&gt;• Retention policies&lt;br/&gt;• Compression algorithms"]
        LOG_STORE["📚 Log Storage&lt;br/&gt;• Elasticsearch cluster&lt;br/&gt;• Full-text search&lt;br/&gt;• Log rotation&lt;br/&gt;• Index optimization"]
        TRACE_STORE["🗂️ Trace Storage&lt;br/&gt;• Jaeger backend&lt;br/&gt;• Span storage&lt;br/&gt;• Service maps&lt;br/&gt;• Performance analytics"]
    end
    
    subgraph Visualization["📊 Visualization Layer"]
        DASHBOARD["📈 Monitoring Dashboard&lt;br/&gt;• Grafana interface&lt;br/&gt;• Real-time charts&lt;br/&gt;• Custom widgets&lt;br/&gt;• Drill-down capabilities"]
        ALERTS["🚨 Alert System&lt;br/&gt;• PagerDuty integration&lt;br/&gt;• Escalation chains&lt;br/&gt;• Alert correlation&lt;br/&gt;• Silence management"]
        REPORTS["📋 Automated Reports&lt;br/&gt;• Scheduled generation&lt;br/&gt;• Performance summaries&lt;br/&gt;• SLA compliance&lt;br/&gt;• Trend analysis"]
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
    
    style TSDB fill:#e3f2fd,stroke:#1976d2,stroke-width:4px
    style DASHBOARD fill:#e8f5e8,stroke:#388e3c,stroke-width:4px
    style ALERTS fill:#ffcdd2,stroke:#d32f2f,stroke-width:4px
    style AGGREGATOR fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    style LOG_STORE fill:#fff3e0,stroke:#f57c00,stroke-width:3px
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
    subgraph Client["🖥️ Client Layer"]
        WEB["🌐 Web Browser"]
        MOBILE["📱 Mobile App"]
        API_CLIENT["🔗 API Clients"]
    end
    
    subgraph LoadBalancer["⚖️ Load Balancer"]
        LB["🔀 NGINX Load Balancer"]
    end
    
    subgraph Application["🏗️ Application Layer"]
        FRONTEND["⚛️ React Frontend"]
        BACKEND["🚀 FastAPI Backend"]
    end
    
    subgraph Processing["🧠 Data Processing"]
        ML_ENGINE["🤖 ML Processing Engine"]
        DATA_VALIDATOR["✅ Data Validation Service"]
        FEATURE_ENG["🔧 Feature Engineering"]
    end
    
    subgraph Storage["💾 Storage Layer"]
        POSTGRES["🐘 PostgreSQL"]
        REDIS["⚡ Redis Cache"]
        FILE_STORAGE["📁 File Storage"]
    end
    
    subgraph External["🔌 External Services"]
        OBD["🚗 OBD-II Systems"]
        CAN["🔗 CAN Bus"]
        BMS["🔋 Battery Management Systems"]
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
    
    style ML_ENGINE fill:#e1f5fe,stroke:#01579b,stroke-width:3px
    style POSTGRES fill:#f3e5f5,stroke:#4a148c,stroke-width:3px
    style REDIS fill:#ffebee,stroke:#b71c1c,stroke-width:3px
    style BACKEND fill:#e8f5e8,stroke:#1b5e20,stroke-width:3px
    style FRONTEND fill:#fff3e0,stroke:#e65100,stroke-width:3px
    style LB fill:#f1f8e9,stroke:#33691e,stroke-width:3px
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

### Entity Relationship Diagram

```mermaid
erDiagram
    USERS {
        int id PK "🔑 Primary Key"
        string username UK "👤 Unique Username"
        string email UK "📧 Unique Email"
        string hashed_password "🔒 Encrypted Password"
        string first_name "👨‍💼 First Name"
        string last_name "👨‍💼 Last Name"
        boolean is_active "✅ Account Status"
        datetime created_at "📅 Creation Date"
        datetime updated_at "🔄 Last Update"
    }
    
    VEHICLES {
        int id PK "🔑 Primary Key"
        int user_id FK "👤 Owner Reference"
        string name "🚗 Vehicle Name"
        string make "🏭 Manufacturer"
        string model "🚙 Model Name"
        int year "📅 Year"
        float battery_capacity "🔋 kWh Capacity"
        string battery_type "⚡ Battery Chemistry"
        datetime created_at "📅 Creation Date"
        datetime updated_at "🔄 Last Update"
    end
    
    BATTERY_DATA {
        int id PK "🔑 Primary Key"
        int vehicle_id FK "🚗 Vehicle Reference"
        float state_of_health "💚 SOH Percentage"
        float state_of_charge "🔋 SOC Percentage"
        float voltage "⚡ Volts"
        float current "🌊 Amperes"
        float temperature "🌡️ Celsius"
        int cycle_count "🔄 Charge Cycles"
        float capacity_fade "📉 Degradation %"
        float internal_resistance "⚡ Ohms"
        datetime measurement_timestamp "⏰ Measurement Time"
        string data_source "📊 Data Origin"
        datetime created_at "📅 Creation Date"
    }
    
    ML_MODELS {
        int id PK "🔑 Primary Key"
        int user_id FK "👤 Creator Reference"
        int vehicle_id FK "🚗 Target Vehicle"
        string name "🤖 Model Name"
        string model_type "🧠 Algorithm Type"
        string description "📝 Description"
        json parameters "⚙️ Configuration"
        boolean is_trained "🎯 Training Status"
        float training_score "📈 Training R²"
        float validation_score "✅ Validation R²"
        float test_score "🎯 Test R²"
        string model_file_path "💾 File Location"
        json feature_columns "📊 Input Features"
        string target_column "🎯 Target Variable"
        datetime created_at "📅 Creation Date"
        datetime updated_at "🔄 Last Update"
        datetime last_trained_at "🏋️ Last Training"
    }
    
    PREDICTIONS {
        int id PK "🔑 Primary Key"
        int model_id FK "🤖 Model Reference"
        json input_data "📊 Input Features"
        float predicted_soh "🔮 Predicted SOH"
        json confidence_interval "📊 Uncertainty Range"
        datetime estimated_failure_date "⚠️ Failure Date"
        float failure_probability "🎲 Failure Risk"
        datetime prediction_timestamp "⏰ Prediction Time"
        string prediction_type "📋 Prediction Category"
    }
    
    USERS ||--o{ VEHICLES : "👤 owns 🚗"
    USERS ||--o{ ML_MODELS : "👤 creates 🤖"
    VEHICLES ||--o{ BATTERY_DATA : "🚗 generates 📊"
    VEHICLES ||--o{ ML_MODELS : "🚗 trains_on 🤖"
    ML_MODELS ||--o{ PREDICTIONS : "🤖 produces 🔮"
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
    subgraph Ingestion["📥 Data Ingestion Pipeline"]
        RAW["📊 Raw Battery Data<br/>• CSV Files<br/>• Excel Files<br/>• API Streams"]
        VALIDATE["✅ Data Validation<br/>• Schema Check<br/>• Range Validation<br/>• Type Conversion"]
        CLEAN["🧹 Data Cleaning<br/>• Missing Values<br/>• Outlier Removal<br/>• Noise Reduction"]
    end
    
    subgraph Engineering["🔧 Feature Engineering Pipeline"]
        EXTRACT["🎯 Feature Extraction<br/>• SOH, SOC, Voltage<br/>• Temperature, Current<br/>• Cycle Count"]
        TRANSFORM["⚙️ Feature Transformation<br/>• Power = V × I<br/>• Temp² = T²<br/>• Log Cycles"]
        SELECT["🎨 Feature Selection<br/>• Correlation Analysis<br/>• Importance Ranking<br/>• Dimensionality Reduction"]
    end
    
    subgraph Training["🎓 Model Training Pipeline"]
        SPLIT["🔀 Train/Test Split<br/>• Temporal Split<br/>• Stratified Sampling<br/>• 80/20 Ratio"]
        TRAIN["🏋️ Model Training<br/>• Algorithm Selection<br/>• Hyperparameter Tuning<br/>• Cross Validation"]
        VALIDATE_MODEL["📊 Model Validation<br/>• R² Score<br/>• RMSE, MAE<br/>• Confusion Matrix"]
        PERSIST["💾 Model Persistence<br/>• Model Serialization<br/>• Version Control<br/>• Metadata Storage"]
    end
    
    subgraph Prediction["🔮 Prediction Pipeline"]
        LOAD["📂 Model Loading<br/>• Deserialization<br/>• Memory Optimization<br/>• Cache Management"]
        PREDICT["🎯 Prediction Generation<br/>• Real-time Inference<br/>• Batch Processing<br/>• Uncertainty Quantification"]
        POSTPROCESS["✨ Post Processing<br/>• Result Validation<br/>• Format Conversion<br/>• Confidence Intervals"]
        STORE["💾 Result Storage<br/>• Database Insert<br/>• Audit Trail<br/>• Performance Metrics"]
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
    
    style RAW fill:#e3f2fd,stroke:#0277bd,stroke-width:3px
    style TRAIN fill:#e8f5e8,stroke:#2e7d32,stroke-width:3px
    style PREDICT fill:#fff3e0,stroke:#f57c00,stroke-width:3px
    style VALIDATE fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    style STORE fill:#ffebee,stroke:#c62828,stroke-width:3px
```

### Algorithm Selection Framework

#### Model Categories and Use Cases

```mermaid
mindmap
  root((🧠 ML Algorithms<br/>Battery Health Prediction))
    🔬 Classical Models
      📊 Linear Regression
        ⚡ Simple trends
        🚀 Fast training
        📈 Interpretable results
        🎯 Baseline model
      📈 Polynomial Regression
        🌊 Non-linear patterns
        📐 Curve fitting
        ⚖️ Medium complexity
        🔄 Feature expansion
      🌳 Random Forest
        🛡️ Robust to noise
        🔍 Feature importance
        🏗️ Ensemble method
        📊 Overfitting resistance
    🚀 Advanced Models
      🎯 Support Vector Machine
        🧩 Complex boundaries
        🔧 Kernel methods
        📏 High dimensional data
        ⚡ Memory efficient
      🕸️ Neural Networks MLP
        🌊 Non-linear approximation
        🔍 Hidden patterns
        🎯 Universal approximators
        🔄 Backpropagation
    ⏰ Time Series Models
      🧠 LSTM Networks
        💾 Long-term dependencies
        📊 Sequential patterns
        🔄 Memory mechanisms
        🎯 Gradient flow control
      ⚡ GRU Networks
        🚀 Efficient training
        📐 Simplified architecture
        🎯 Gradient optimization
        ⚖️ Parameter efficiency
      🔻 Perceptron
        📊 Baseline comparison
        🎯 Simple classification
        📏 Linear separation
        🚀 Fast computation
```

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
    subgraph Gateway["🚪 API Gateway Layer"]
        GATEWAY["🌐 API Gateway<br/>• Request Routing<br/>• Load Balancing<br/>• SSL Termination"]
        AUTH["🔐 Authentication Middleware<br/>• JWT Validation<br/>• Token Refresh<br/>• Session Management"]
        RATE["⚡ Rate Limiting<br/>• Request Throttling<br/>• DDoS Protection<br/>• Fair Usage Policy"]
        LOG["📝 Request Logging<br/>• Access Logs<br/>• Performance Metrics<br/>• Error Tracking"]
    end
    
    subgraph CoreServices["🏗️ Core Services"]
        AUTH_SVC["🔑 Authentication Service<br/>• User Login/Logout<br/>• Token Generation<br/>• Password Management"]
        USER_SVC["👤 User Management Service<br/>• Profile Management<br/>• Role Assignment<br/>• User Preferences"]
        VEHICLE_SVC["🚗 Vehicle Management Service<br/>• Fleet Management<br/>• Vehicle Registration<br/>• Metadata Storage"]
        DATA_SVC["📊 Battery Data Service<br/>• Data Ingestion<br/>• Validation Pipeline<br/>• Historical Storage"]
        MODEL_SVC["🤖 ML Model Service<br/>• Training Pipeline<br/>• Model Versioning<br/>• Inference Engine"]
        PRED_SVC["🔮 Prediction Service<br/>• Real-time Predictions<br/>• Batch Processing<br/>• Result Analysis"]
    end
    
    subgraph Supporting["🔧 Supporting Services"]
        FILE_SVC["📁 File Upload Service<br/>• CSV/Excel Processing<br/>• Format Validation<br/>• Storage Management"]
        NOTIF_SVC["🔔 Notification Service<br/>• Email Alerts<br/>• Push Notifications<br/>• Event Triggers"]
        AUDIT_SVC["📋 Audit Service<br/>• Activity Logging<br/>• Compliance Tracking<br/>• Security Events"]
        CACHE_SVC["⚡ Caching Service<br/>• Redis Management<br/>• Cache Invalidation<br/>• Performance Optimization"]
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
    
    style AUTH_SVC fill:#ffcdd2,stroke:#c62828,stroke-width:3px
    style MODEL_SVC fill:#c8e6c9,stroke:#2e7d32,stroke-width:3px
    style PRED_SVC fill:#bbdefb,stroke:#1565c0,stroke-width:3px
    style GATEWAY fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    style FILE_SVC fill:#fff3e0,stroke:#e65100,stroke-width:3px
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
    participant C as 🖥️ Client<br/>Web/Mobile App
    participant G as 🚪 API Gateway<br/>NGINX Load Balancer
    participant A as 🔐 Auth Service<br/>JWT Management
    participant R as 🏗️ Resource Service<br/>Business Logic
    participant D as 🐘 Database<br/>PostgreSQL
    
    Note over C,D: 🔄 Authentication & Authorization Flow
    
    C->>+G: 1️⃣ Request with JWT Token<br/>Authorization: Bearer <token>
    Note right of C: User sends authenticated request
    
    G->>+A: 2️⃣ Validate Token<br/>Extract claims & verify signature
    Note right of G: Gateway forwards token for validation
    
    A->>+D: 3️⃣ Verify User & Permissions<br/>SELECT user, roles FROM users
    Note right of A: Check user exists and is active
    
    D-->>-A: 4️⃣ User Info & Roles<br/>{ id, username, roles, permissions }
    Note left of D: Return user data and authorization info
    
    A-->>-G: 5️⃣ Validation Result<br/>✅ Valid or ❌ Invalid
    Note left of A: Return validation status with user context
    
    alt Token Valid ✅
        G->>+R: 6️⃣ Authorized Request<br/>With user context
        Note right of G: Forward request with user information
        
        R->>+D: 7️⃣ Execute Business Logic<br/>Resource-specific operations
        Note right of R: Perform authorized operations
        
        D-->>-R: 8️⃣ Query Results<br/>Filtered by user permissions
        Note left of D: Return user-scoped data
        
        R-->>-G: 9️⃣ Response Data<br/>JSON formatted response
        Note left of R: Return processed business data
        
        G-->>-C: 🔟 Final Response<br/>HTTP 200 + Data
        Note left of G: Send successful response to client
    else Token Invalid ❌
        A-->>G: ❌ Unauthorized
        G-->>C: 🚫 HTTP 401 Unauthorized<br/>{ error: "Invalid token" }
        Note left of G: Reject request and return error
    end
    
    Note over C,D: 🔒 Security: All communications over HTTPS/TLS
```

---

## Data Processing Pipeline

### Data Ingestion Architecture

```mermaid
flowchart LR
    subgraph Sources["📊 Data Sources"]
        CSV["📄 CSV Files<br/>• Comma separated<br/>• UTF-8 encoding<br/>• Header validation"]
        EXCEL["📊 Excel Files<br/>• .xlsx format<br/>• Multi-sheet support<br/>• Formula extraction"]
        API["🔌 External APIs<br/>• REST endpoints<br/>• WebSocket streams<br/>• OAuth authentication"]
        STREAM["🌊 Real-time Streams<br/>• MQTT protocol<br/>• Apache Kafka<br/>• Message queuing"]
    end
    
    subgraph Ingestion["🔄 Ingestion Layer"]
        PARSER["🧩 File Parsers<br/>• pandas read_csv<br/>• openpyxl library<br/>• Error handling"]
        VALIDATOR["✅ Schema Validators<br/>• Pydantic models<br/>• Type checking<br/>• Range validation"]
        TRANSFORMER["⚙️ Data Transformers<br/>• Column mapping<br/>• Unit conversion<br/>• Standardization"]
    end
    
    subgraph Processing["⚡ Processing Queue"]
        QUEUE["📬 Message Queue<br/>• Redis pub/sub<br/>• Task priority<br/>• Dead letter queue"]
        WORKER["👷 Background Workers<br/>• Celery workers<br/>• Distributed processing<br/>• Auto-scaling"]
        MONITOR["👁️ Process Monitor<br/>• Task status<br/>• Progress tracking<br/>• Error alerting"]
    end
    
    subgraph Storage["💾 Storage"]
        STAGING["🏗️ Staging Tables<br/>• Temporary storage<br/>• Data validation<br/>• Pre-processing"]
        PRODUCTION["🏭 Production Tables<br/>• Normalized schema<br/>• Indexed columns<br/>• Partitioned data"]
        AUDIT["📋 Audit Logs<br/>• Change tracking<br/>• Data lineage<br/>• Compliance records"]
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
    
    style QUEUE fill:#e1f5fe,stroke:#0277bd,stroke-width:3px
    style WORKER fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    style PRODUCTION fill:#e8f5e8,stroke:#2e7d32,stroke-width:3px
    style PARSER fill:#fff3e0,stroke:#f57c00,stroke-width:3px
    style VALIDATOR fill:#ffebee,stroke:#c62828,stroke-width:3px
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
    subgraph Shell["🏠 App Shell Architecture"]
        APP["⚛️ App Component<br/>• Root component<br/>• Provider setup<br/>• Global error boundary"]
        ROUTER["🛣️ React Router<br/>• Route definitions<br/>• Navigation guards<br/>• Dynamic imports"]
        LAYOUT["🖼️ Layout Component<br/>• Sidebar navigation<br/>• Header/Footer<br/>• Responsive design"]
    end
    
    subgraph Authentication["🔐 Authentication Layer"]
        AUTH_CONTEXT["🎭 Auth Context<br/>• User state management<br/>• Token handling<br/>• Login/Logout logic"]
        PROTECTED["🛡️ Protected Routes<br/>• Route guards<br/>• Permission checks<br/>• Redirect logic"]
        LOGIN["🔑 Login Component<br/>• Form validation<br/>• JWT storage<br/>• Error handling"]
    end
    
    subgraph Pages["📄 Core Pages"]
        DASHBOARD["📊 Dashboard<br/>• KPI overview<br/>• Chart widgets<br/>• Real-time data"]
        VEHICLES["🚗 Vehicle Management<br/>• CRUD operations<br/>• Fleet overview<br/>• Detail views"]
        DATA_UPLOAD["📤 Data Upload<br/>• File processing<br/>• Progress tracking<br/>• Validation feedback"]
        MODELS["🤖 ML Models<br/>• Training interface<br/>• Performance metrics<br/>• Model comparison"]
        PREDICTIONS["🔮 Predictions<br/>• Forecast visualization<br/>• Threshold analysis<br/>• Export capabilities"]
    end
    
    subgraph Components["🧩 Shared Components"]
        CHARTS["📈 Chart Components<br/>• Recharts integration<br/>• Interactive plotting<br/>• Data visualization"]
        TABLES["📋 Data Tables<br/>• Ant Design tables<br/>• Sorting/Filtering<br/>• Pagination"]
        FORMS["📝 Form Components<br/>• Validation logic<br/>• Field components<br/>• Error handling"]
        MODALS["🪟 Modal Components<br/>• Overlay management<br/>• Form dialogs<br/>• Confirmation alerts"]
    end
    
    subgraph Services["🔧 Services Layer"]
        API_SERVICE["🌐 API Service<br/>• Axios configuration<br/>• Request interceptors<br/>• Error handling"]
        ERROR_HANDLER["⚠️ Error Handler<br/>• Global error boundary<br/>• User notifications<br/>• Logging service"]
        UTILS["🛠️ Utility Functions<br/>• Date formatting<br/>• Data transformation<br/>• Helper methods"]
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
    
    style AUTH_CONTEXT fill:#ffcdd2,stroke:#c62828,stroke-width:3px
    style API_SERVICE fill:#c8e6c9,stroke:#2e7d32,stroke-width:3px
    style CHARTS fill:#bbdefb,stroke:#1565c0,stroke-width:3px
    style DASHBOARD fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    style FORMS fill:#fff3e0,stroke:#f57c00,stroke-width:3px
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
    subgraph Threats["🚨 External Threat Vectors"]
        DDOS["💥 DDoS Attacks<br/>• Volumetric attacks<br/>• Protocol attacks<br/>• Application layer"]
        INJECTION["💉 SQL Injection<br/>• Union-based<br/>• Boolean-based<br/>• Time-based blind"]
        XSS["🕷️ Cross-Site Scripting<br/>• Stored XSS<br/>• Reflected XSS<br/>• DOM-based XSS"]
        CSRF["🔄 Cross-Site Request Forgery<br/>• State-changing requests<br/>• Token bypass<br/>• Same-origin bypass"]
    end
    
    subgraph Defense["🛡️ Security Defense Layers"]
        WAF["🔥 Web Application Firewall<br/>• OWASP rule sets<br/>• Custom signatures<br/>• Geo-blocking"]
        RATE_LIMIT["⏱️ Rate Limiting<br/>• Sliding window<br/>• Token bucket<br/>• Per-user limits"]
        INPUT_VAL["✅ Input Validation<br/>• Pydantic schemas<br/>• Sanitization<br/>• Type checking"]
        OUTPUT_ENC["🔐 Output Encoding<br/>• HTML encoding<br/>• URL encoding<br/>• JSON escaping"]
    end
    
    subgraph Authentication["🔑 Authentication & Authorization"]
        JWT["🎟️ JWT Tokens<br/>• HS256 algorithm<br/>• Expiration handling<br/>• Refresh mechanism"]
        BCRYPT["🔒 Password Hashing<br/>• bcrypt algorithm<br/>• Salt generation<br/>• Cost factor 12"]
        MFA["🔐 Multi-Factor Auth<br/>• TOTP support<br/>• SMS backup<br/>• Recovery codes"]
        RBAC["👥 Role-Based Access<br/>• Hierarchical roles<br/>• Resource permissions<br/>• Policy engine"]
    end
    
    subgraph Protection["🛡️ Data Protection"]
        ENCRYPT_TRANSIT["🔒 TLS Encryption<br/>• TLS 1.3 protocol<br/>• Perfect forward secrecy<br/>• HSTS headers"]
        ENCRYPT_REST["💾 Database Encryption<br/>• AES-256 encryption<br/>• Field-level encryption<br/>• Key rotation"]
        KEY_MGMT["🗝️ Key Management<br/>• HSM integration<br/>• Key derivation<br/>• Secure storage"]
        AUDIT_LOG["📝 Audit Logging<br/>• Immutable logs<br/>• Digital signatures<br/>• SIEM integration"]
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
    
    style WAF fill:#ffcdd2,stroke:#c62828,stroke-width:4px
    style JWT fill:#c8e6c9,stroke:#2e7d32,stroke-width:4px
    style ENCRYPT_TRANSIT fill:#bbdefb,stroke:#1565c0,stroke-width:4px
    style INPUT_VAL fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    style AUDIT_LOG fill:#fff3e0,stroke:#f57c00,stroke-width:3px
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
    subgraph Development["🛠️ Development Environment"]
        DEV_FE["⚛️ Frontend Container<br/>• Hot reload enabled<br/>• Source maps<br/>• Dev server on :3000"]
        DEV_BE["🚀 Backend Container<br/>• Auto-restart on changes<br/>• Debug mode enabled<br/>• API server on :8000"]
        DEV_DB["🐘 Database Container<br/>• PostgreSQL 15<br/>• Development data<br/>• Exposed port :5432"]
    end
    
    subgraph Testing["🧪 Testing Pipeline"]
        TEST_FE["🎯 Frontend Tests<br/>• Jest unit tests<br/>• React Testing Library<br/>• Cypress E2E tests"]
        TEST_BE["✅ Backend Tests<br/>• PyTest framework<br/>• Coverage reporting<br/>• Integration tests"]
        TEST_INT["🔗 Integration Tests<br/>• API contract testing<br/>• Database migrations<br/>• End-to-end workflows"]
    end
    
    subgraph Production["🏭 Production Environment"]
        PROD_LB["⚖️ Load Balancer<br/>• NGINX proxy<br/>• SSL termination<br/>• Health checks"]
        PROD_FE["🌐 Frontend Instances<br/>• Static file serving<br/>• CDN integration<br/>• Gzip compression"]
        PROD_BE["⚡ Backend Instances<br/>• Gunicorn WSGI<br/>• Auto-scaling<br/>• Process monitoring"]
        PROD_DB["🗄️ Database Cluster<br/>• Master-slave replication<br/>• Automated backups<br/>• Connection pooling"]
        PROD_CACHE["🚀 Redis Cluster<br/>• Session storage<br/>• Query caching<br/>• Pub/sub messaging"]
    end
    
    subgraph Monitoring["📊 Monitoring & Observability"]
        METRICS["📈 Metrics Collection<br/>• Prometheus scraping<br/>• Custom metrics<br/>• Business KPIs"]
        LOGS["📝 Log Aggregation<br/>• Centralized logging<br/>• Log rotation<br/>• Search capabilities"]
        ALERTS["🚨 Alert Manager<br/>• PagerDuty integration<br/>• Escalation policies<br/>• Incident response"]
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
    
    style DEV_FE fill:#e3f2fd,stroke:#0277bd,stroke-width:3px
    style PROD_FE fill:#e8f5e8,stroke:#2e7d32,stroke-width:3px
    style METRICS fill:#fff3e0,stroke:#f57c00,stroke-width:3px
    style PROD_LB fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    style TEST_FE fill:#ffebee,stroke:#c62828,stroke-width:3px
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
flowchart LR
    CLIENT["🖥️ Client Request<br/>• User interaction<br/>• API call<br/>• Resource request"]
    
    CDN["🌐 CDN Cache<br/>• Global edge locations<br/>• Static asset caching<br/>• Geographic distribution<br/>• 99.9% cache hit ratio"]
    
    APP["⚡ Application Cache<br/>• Redis in-memory storage<br/>• Query result caching<br/>• Session management<br/>• TTL-based expiration"]
    
    DB_CACHE["💾 Database Cache<br/>• PostgreSQL buffer pool<br/>• Query plan caching<br/>• Connection pooling<br/>• Prepared statements"]
    
    DATABASE["🐘 Production Database<br/>• Master-slave replication<br/>• Read replicas<br/>• Automated partitioning<br/>• Index optimization"]
    
    CLIENT --> CDN
    CDN --> APP
    APP --> DB_CACHE
    DB_CACHE --> DATABASE
    
    CDN -.->|"⚡ Cache Hit<br/>~10ms response"| CLIENT
    APP -.->|"🚀 Memory Hit<br/>~50ms response"| CLIENT
    DB_CACHE -.->|"💽 Buffer Hit<br/>~100ms response"| APP
    
    style CDN fill:#e3f2fd,stroke:#0277bd,stroke-width:4px
    style APP fill:#f1f8e9,stroke:#388e3c,stroke-width:4px
    style DB_CACHE fill:#fff3e0,stroke:#f57c00,stroke-width:4px
    style DATABASE fill:#ffebee,stroke:#d32f2f,stroke-width:3px
    style CLIENT fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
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
    subgraph Collection["📊 Data Collection Layer"]
        APP_METRICS["📱 Application Metrics<br/>• Response times<br/>• Error rates<br/>• Request throughput<br/>• Custom business metrics"]
        SYS_METRICS["💻 System Metrics<br/>• CPU utilization<br/>• Memory consumption<br/>• Disk I/O operations<br/>• Network bandwidth"]
        LOG_DATA["📝 Log Data<br/>• Application logs<br/>• Access logs<br/>• Error logs<br/>• Security events"]
        TRACE_DATA["🔍 Trace Data<br/>• Distributed tracing<br/>• Request correlation<br/>• Performance profiling<br/>• Dependency mapping"]
    end
    
    subgraph Processing["⚙️ Data Processing Layer"]
        AGGREGATOR["📊 Data Aggregator<br/>• Metric aggregation<br/>• Time-series processing<br/>• Statistical calculations<br/>• Anomaly detection"]
        PROCESSOR["🔄 Stream Processor<br/>• Real-time processing<br/>• Event correlation<br/>• Pattern recognition<br/>• Alert triggering"]
        ENRICHER["✨ Data Enricher<br/>• Context addition<br/>• Metadata tagging<br/>• Geographic mapping<br/>• User correlation"]
    end
    
    subgraph Storage["💾 Storage Layer"]
        TSDB["⏰ Time Series DB<br/>• InfluxDB/Prometheus<br/>• High-frequency data<br/>• Retention policies<br/>• Compression algorithms"]
        LOG_STORE["📚 Log Storage<br/>• Elasticsearch cluster<br/>• Full-text search<br/>• Log rotation<br/>• Index optimization"]
        TRACE_STORE["🗂️ Trace Storage<br/>• Jaeger backend<br/>• Span storage<br/>• Service maps<br/>• Performance analytics"]
    end
    
    subgraph Visualization["📊 Visualization Layer"]
        DASHBOARD["📈 Monitoring Dashboard<br/>• Grafana interface<br/>• Real-time charts<br/>• Custom widgets<br/>• Drill-down capabilities"]
        ALERTS["🚨 Alert System<br/>• PagerDuty integration<br/>• Escalation chains<br/>• Alert correlation<br/>• Silence management"]
        REPORTS["📋 Automated Reports<br/>• Scheduled generation<br/>• Performance summaries<br/>• SLA compliance<br/>• Trend analysis"]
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
    
    style TSDB fill:#e3f2fd,stroke:#1976d2,stroke-width:4px
    style DASHBOARD fill:#e8f5e8,stroke:#388e3c,stroke-width:4px
    style ALERTS fill:#ffcdd2,stroke:#d32f2f,stroke-width:4px
    style AGGREGATOR fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    style LOG_STORE fill:#fff3e0,stroke:#f57c00,stroke-width:3px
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

This technical wiki provides comprehensive documentation of the EV Battery Health Predictor system architecture, enabling development teams, system administrators, and technical stakeholders to understand, maintain, and extend the platform effectively.