# LLM Travel Planner

Plan a full trip in one request. The app pulls live flight and hotel options from Skyscanner, retrieves destination highlights from 363 U.S. city guides, and has a locally running Llama 2 model write a day-by-day itinerary that streams to the browser as it is generated.

Everything runs locally and uses free tiers: no paid LLM API is required.

## How it works

```mermaid
flowchart LR
    U[User form: cities, dates, travelers] --> A[Flask app]
    A --> F[Skyscanner flights API]
    A --> H[Skyscanner hotels API]
    S[visittheusa.com city guides] -->|scrape.py| D[(363 city text files)]
    D -->|chunk + embed| V[(ChromaDB vector store)]
    A -->|"highlights for destination?"| V
    F --> P[Prompt: top 5 flights + top 5 hotels + retrieved highlights]
    H --> P
    V --> P
    P --> L[Llama 2 via Ollama]
    L -->|streamed tokens| U
```

1. The user enters source, destination, dates, and number of travelers.
2. The app resolves airport and city IDs, then fetches the top 5 flights and top 5 hotels from Skyscanner (with retries).
3. A retrieval step searches the city-guide vector store for highlights and tips about the destination.
4. Flights, hotels, and the retrieved context go into one prompt for Llama 2, which plans the itinerary.
5. The itinerary streams back to the page token by token.

## Tech stack

| Layer | Tools |
| --- | --- |
| Web app | Python, Flask, HTML/CSS templates, streamed responses |
| Live data | Skyscanner API via RapidAPI (flights and hotels) |
| Knowledge base | BeautifulSoup scraper over visittheusa.com, 363 city guides |
| Retrieval | LangChain text splitter (1,000-character chunks, 200 overlap), Ollama embeddings, ChromaDB |
| LLM | Llama 2, running locally with Ollama |

## Run it locally

1. Install [Ollama](https://ollama.com) and pull the model: `ollama pull llama2`
2. Install the Python packages: `pip install flask requests ollama langchain langchain-community chromadb beautifulsoup4`
3. Get a free RapidAPI key for the Skyscanner API and set it: `export RAPIDAPI_KEY=your_key_here`
4. Build the city-guide knowledge base: `python scrape.py`
5. Start the app: `python app.py`, then open http://localhost:5000

## What I'd improve next

- Add an evaluation set of trip requests to measure itinerary quality and grounding
- Cache API responses to stay within free-tier rate limits
- Swap Llama 2 for a newer open model and compare quality and latency
