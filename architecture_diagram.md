# Supplier 360 Architecture Diagram

Below is a high-level architecture diagram of the Supplier Risk Radar solution based on the codebase.

```mermaid
flowchart TD
    subgraph Data Sources
        News[Google News RSS]
        Internal[Internal Operational Data\nCSV / Databases]
        SupplierMaster[Supplier Master Data\nTickers/Unique IDs]
    end

    subgraph Automated Pipeline (Python Scripts)
        Scraper[scrape_news.py\nFetch News]
        Sentiment[ml_model_sentiment.py\nvaderSentiment Analysis]
        Translator[Deep Translator / Googletrans]
        UpdateDB[update_mongodb_today.py\nUpdate DB & Alerting]
        EmailAuth[SMTP Server]
    end

    subgraph Analytics & ML Pipeline (Jupyter Notebooks)
        Preprocessing[Data Processing\nInvoice, Delivery, Quality]
        PCA[PCA Models\nDimensionality Reduction]
        Clustering[Clustering Models\nSupplier Segmentation]
        Combine[combine_risk_score.ipynb\nUnified Risk Aggregator]
    end

    subgraph Storage
        MongoDB[(MongoDB\nsupplier_risk_retail)]
        ProcessedData[(Processed Datasets)]
    end

    subgraph Presentation Layer
        PowerBI[Power BI Dashboards\n.pbix files]
        EmailUsers[Stakeholders\nEmail Alerts]
    end

    %% Flow connections
    News --> Scraper
    SupplierMaster --> Scraper
    Scraper --> Sentiment
    Sentiment --> Translator
    Translator --> UpdateDB
    UpdateDB --> MongoDB
    UpdateDB --> EmailAuth
    EmailAuth --> EmailUsers

    Internal --> Preprocessing
    Preprocessing --> PCA
    PCA --> Clustering
    Clustering --> Combine
    
    MongoDB --> Combine
    Combine --> ProcessedData
    ProcessedData --> PowerBI
    
    classDef source fill:#e1f5fe,stroke:#03a9f4,stroke-width:2px;
    classDef auto fill:#fff3e0,stroke:#ff9800,stroke-width:2px;
    classDef ml fill:#e8f5e9,stroke:#4caf50,stroke-width:2px;
    classDef storage fill:#ede7f6,stroke:#673ab7,stroke-width:2px;
    classDef pres fill:#fce4ec,stroke:#e91e63,stroke-width:2px;
    
    class News,Internal,SupplierMaster source;
    class Scraper,Sentiment,Translator,UpdateDB auto;
    class Preprocessing,PCA,Clustering,Combine ml;
    class MongoDB,ProcessedData storage;
    class PowerBI,EmailUsers pres;
```

## Key Components:
- **Data Sources**: Gathers external public news via RSS and internal operational/financial metrics.
- **Automated Pipeline**: Continuously updates external sentiment data and pushes critical negative alerts.
- **Analytics & ML**: Core data science engine processing operational risk models (PCA & Clustering).
- **Storage**: Centralized data lake (MongoDB and structured files).
- **Presentation**: Business visualization and live email alerting system.
