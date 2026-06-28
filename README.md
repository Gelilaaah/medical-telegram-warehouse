📦 Shipping a Data Product: From Raw Telegram Data to an Analytical API



An end-to-end data engineering project that transforms raw Telegram data into a production-ready analytical data product using Telethon, PostgreSQL, dbt, YOLOv8, FastAPI, and Dagster.



&#x20;📖 Project Overview



Healthcare-related businesses in Ethiopia actively use Telegram to advertise pharmaceutical and medical products. However, this information is scattered across multiple channels and exists primarily as unstructured text and images.



This project builds a modern ELT (Extract, Load, Transform) pipeline that collects Telegram data, stores it in a PostgreSQL data warehouse, enriches image data using computer vision, and exposes analytical insights through a REST API.



The pipeline follows modern data engineering best practices by separating ingestion, transformation, enrichment, orchestration, and serving into independent components.



🎯 Business Problem



The objective is to generate actionable insights from Ethiopian medical Telegram channels by answering questions such as:



* &#x20;Which medical products are mentioned most frequently?
* &#x20;How do product prices vary across channels?
* &#x20;Which Telegram channels publish the most visual content?
* &#x20;Do promotional posts receive more engagement?
* &#x20;What are the daily and weekly posting trends?



&#x20;🏗️ Architecture



Telegram Channels

&#x20;       │

&#x20;       ▼

&#x20;Telethon Scraper

&#x20;       │

&#x20;       ▼

&#x20;Raw Data Lake (JSON + Images)

&#x20;       │

&#x20;       ▼

&#x20;PostgreSQL (Raw Schema)

&#x20;       │

&#x20;       ▼

dbt Transformations

(Staging → Star Schema)

&#x20;       │

&#x20;       ▼

YOLOv8 Object Detection

&#x20;       │

&#x20;       ▼

Image Detection Fact Table

&#x20;       │

&#x20;       ▼

FastAPI Analytical API

&#x20;       │

&#x20;       ▼

End Users / Dashboards



Pipeline orchestration is handled using Dagster, allowing the complete workflow to be executed automatically.



&#x20;🛠️ Technologies Used



| Technology | Purpose                   |

| ---------- | ------------------------- |

| Python     | Core programming language |

| Telethon   | Telegram data extraction  |

| PostgreSQL | Data warehouse            |

| dbt        | Data transformation       |

| SQLAlchemy | Database ORM              |

| FastAPI    | REST API                  |

| YOLOv8     | Image object detection    |

| Dagster    | Pipeline orchestration    |

| Docker     | Containerization          |

| Pydantic   | API validation            |

| Pandas     | Data processing           |



&#x20;📂 Project Structure



medical-telegram-warehouse/



│

├── api/

│   ├── database.py

│   ├── main.py

│   └── schemas.py

│

├── data/

│   ├── raw/

│   │   ├── telegram\_messages/

│   │   └── images/

│   └── processed/

│

├── medical\_warehouse/

│   ├── models/

│   │   ├── staging/

│   │   └── marts/

│   ├── tests/

│   ├── dbt\_project.yml

│   └── profiles.yml

│

├── notebooks/

│

├── scripts/

│

├── src/

│   ├── scraper.py

│   ├── load\_to\_postgres.py

│   └── yolo\_detect.py

│

├── tests/

│

├── docker-compose.yml

├── Dockerfile

├── requirements.txt

├── .env

└── README.md



&#x20;⚙️ Features



Task 1 – Telegram Data Collection



* &#x20;Scrapes public Telegram medical channels
* &#x20;Downloads images from posts
* &#x20;Stores raw JSON data
* &#x20;Organizes files by date and channel
* &#x20;Logs scraping activity and errors



Task 2 – Data Warehouse \& dbt



* &#x20;Loads raw JSON into PostgreSQL
* &#x20;Cleans and standardizes data using dbt
* &#x20;Builds a dimensional star schema
* &#x20;Performs automated data quality tests
* &#x20;Generates documentation



Task 3 – Image Enrichment



* &#x20;Detects objects using YOLOv8
* &#x20;Classifies images into categories
* &#x20;Stores detection results
* &#x20;Integrates image analytics into the warehouse



Task 4 – Analytical API



Provides REST endpoints including:



* &#x20;Top mentioned products
* &#x20;Channel activity
* &#x20;Message search
* &#x20;Visual content statistics



Interactive API documentation is available via Swagger UI.



Task 5 – Pipeline Orchestration



Dagster automates the complete workflow:



* &#x20;Scrape Telegram
* &#x20;Load raw data
* &#x20;Execute dbt transformations
* &#x20;Run YOLO detection
* &#x20;Refresh analytical tables



&#x20;

