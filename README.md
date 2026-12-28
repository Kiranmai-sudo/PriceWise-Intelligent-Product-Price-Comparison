# PriceWise – Intelligent Product Price Comparison

An AI-powered product price comparison chatbot that helps users discover and compare product prices across **Amazon India** and **Flipkart** using natural-language queries.

Built using Python, Large Language Models (LLMs), SerpAPI, FastAPI, and Streamlit, PriceWise identifies exact product models, filters irrelevant accessories, validates product variants, and provides configuration-aware price comparisons.

## Features

- **AI-Powered Chatbot:** Understands natural-language product queries.
- **Multi-Marketplace Search:** Searches Amazon India and Flipkart.
- **Exact Product Matching:** Identifies the requested product model.
- **Variant Detection:** Extracts specifications such as storage capacity and watch size.
- **Accessory Filtering:** Excludes irrelevant listings such as covers, chargers, and screen protectors.
- **Configuration-Aware Comparison:** Compares equivalent product variants.
- **Price Comparison:** Identifies the lowest matching price when valid offers are available.
- **Availability Information:** Displays retrieved stock information.
- **Direct Product Links:** Provides links to marketplace listings.
- **Interactive Interface:** Provides a conversational interface using Streamlit.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| Large Language Model | Groq API |
| LLM Model | openai/gpt-oss-120b |
| Product Search | SerpAPI |
| Backend | FastAPI |
| Frontend | Streamlit |
| API Communication | REST API |
| Data Validation | Pydantic |
| Tunneling | ngrok |

## System Architecture

```text
                 USER
                   |
                   v
           Streamlit Chatbot
                   |
                   v
             FastAPI Backend
                   |
                   v
          LLM Query Extraction
                   |
                   v
          Product Search Engine
              /          \
             v            v
        Amazon India    Flipkart
             \            /
              v          v
          Product Matching
                   |
                   v
          Accessory Filtering
                   |
                   v
          Variant Validation
                   |
                   v
          Price Comparison
                   |
                   v
           Results to User
```

## Implementation

The complete project is implemented inside a single Google Colab notebook.

The notebook contains:

1. Environment setup and library installation.
2. API configuration and LLM initialization.
3. Natural-language product query extraction.
4. Marketplace product search.
5. Exact product matching and filtering.
6. Product variant extraction and validation.
7. Configuration-aware price comparison.
8. FastAPI backend implementation.
9. Streamlit chatbot interface.
10. Application testing and execution.

## How to Run

### 1. Open the Google Colab Notebook

Upload or open the project notebook in Google Colab.

### 2. Configure API Credentials

Configure the required API credentials:

- Groq API key
- SerpAPI key
- ngrok authentication token

Use Google Colab Secrets or environment variables to protect credentials.

### 3. Execute Notebook Cells

Run the notebook cells in sequential order, beginning with dependency installation and ending with the frontend launch.

### 4. Access the Chatbot

Open the generated Streamlit public URL to interact with PriceWise.

## Example Usage

**User Query:**

```text
Compare Samsung Galaxy S25 256GB prices
on Amazon India and Flipkart.
```

**Example Retrieved Results:**

| Marketplace | Product Variant | Price |
|---|---|---:|
| Amazon India | Samsung Galaxy S25 256GB | ₹61,999 |
| Flipkart | 256GB variant not found | Not available |

**Comparison Result:**

The system does not declare a winner because matching 256GB configurations were not retrieved from both marketplaces.

This prevents misleading comparisons between products with different specifications.

*Prices are from a previous test run and are not guaranteed to be current.*

## Key Functionalities

### Natural Language Query Understanding

Uses an LLM to extract product names, brands, and categories from user queries.

### Exact Product Matching

Normalizes product titles and checks whether retrieved listings match the requested model.

### Accessory Filtering

Filters irrelevant listings, including phone covers, chargers, screen protectors, and other accessories.

### Product Variant Validation

Extracts product specifications such as storage capacity, watch case size, and connectivity.

### Intelligent Price Comparison

Compares matching configurations and avoids declaring a cheapest marketplace when equivalent products or valid prices are unavailable.

## Future Enhancements

- Historical product price tracking.
- Price-drop notifications.
- Improved product recommendation functionality.
- Expanded product category support.
- Enhanced product variant identification.
- Product ratings and review analysis.
- Cloud deployment.
- Persistent product and price database.

## Limitations

- Marketplace search coverage depends on third-party API results.
- Product prices and availability can change.
- Not every marketplace listing is guaranteed to be retrieved.
- A complete price comparison requires matching configurations from both marketplaces.

## Disclaimer

PriceWise is an independent educational project and is not affiliated with Amazon or Flipkart. Product information is retrieved through third-party search services and may not always reflect the latest marketplace information.
