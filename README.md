# Analytix Adda

Analytix Adda is a comprehensive data analysis and business intelligence platform designed to transform raw data into actionable insights. It combines traditional data visualization techniques with advanced AI capabilities to help users understand their data better.

## Project Overview

The application is built using a modern tech stack separating the backend logic from the frontend user interface:

- **Backend**: FastAPI (Python) - Handles data processing, logic, and API endpoints.
- **Frontend**: Streamlit (Python) - Provides an interactive and user-friendly web interface.
- **AI Integration**: Google Gemini (and optional OpenAI) - Powers the intelligent agent and automated insights.

## Key Features

### 1. 📊 Interactive Dashboard
- **Data Upload**: Support for CSV, Excel, and PDF files.
- **Data Preview & Filtering**: View detailed data analytics, filter by categories, and slice numeric ranges.
- **Visualizations**: Generate line charts, bar graphs, pie charts, and scatter plots on the fly.

### 2. 📈 Automated Insights
- **Rule-Based Insights**: Automatically generates statistical summaries, top category analysis, and trend detection.
- **LLM Summaries**: Uses AI to provide narrative summaries of your dataset (requires API key).

### 3. 🔮 Forecasting
- **Time-Series Prediction**: Forecast future trends based on historical data using linear regression models.
- **Visuals & Data**: View historical vs. predicted values in interactive charts and download forecast data.

### 4. 🤖 AI Agent
- **Chat Interface**: Ask questions about your data in natural language (multilingual support).
- **Data Analysis**: The agent can calculate sums, averages, and provide specific insights based on the uploaded file.
- **Casual Interaction**: Capable of handling both data-specific queries and casual conversation.

## Tech Stack

- **Python 3.13**
- **FastAPI**: High-performance web framework for APIs.
- **Streamlit**: Rapid frontend development for data apps.
- **Pandas & NumPy**: Data manipulation and analysis.
- **Scikit-learn**: Machine learning for forecasting.
- **Plotly**: Interactive graphing library.
- **Google Generative AI**: For the AI agent features.

## How to Run

1.  **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

2.  **Start the Backend**:
    ```bash
    python -m uvicorn backend.api:app --host 127.0.0.1 --port 8000 --reload
    ```

3.  **Start the Frontend**:
    ```bash
    streamlit run frontend/app.py
    ```
    *Note: Run this from the project root directory.*

4.  **Access the App**:
    Open your browser to `http://localhost:8501` (or `http://localhost:8502`).
