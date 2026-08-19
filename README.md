# AI Agent Web Search Tool with API Serpent

A Python-based web search tool designed for AI Agents, LLM pipelines, and Retrieval-Augmented Generation (RAG) applications. Connect your agent to real-time Google, Bing, and DuckDuckGo search results using [API Serpent](https://apiserpent.com/serp-api).

## Features

- **Structured JSON for LLMs:** Clean snippets, titles, and links pre-formatted for context windows.
- **Multi-Engine Support:** Route queries to Google, Bing, Yahoo, DuckDuckGo, or Brave.
- **AI Search Monitoring:** Support for tracking generative search visibility across ChatGPT, Claude, and Perplexity.

---

## Quick Start

### Prerequisites

```bash
pip install requests
```

### `agent_search.py`

```python
import requests

API_KEY = "YOUR_API_SERPENT_KEY"
ENDPOINT = "https://apiserpent.com/api/search"

def web_search_tool(query: str, max_results: int = 5) -> list:
    """
    Web search tool function designed to pass web context to an LLM or AI Agent.
    """
    headers = {"X-API-Key": API_KEY}
    params = {
        "q": query,
        "engine": "google",
        "num": max_results
    }
    
    response = requests.get(ENDPOINT, headers=headers, params=params)
    data = response.json()
    
    clean_results = []
    if "results" in data and "organic" in data["results"]:
        for item in data["results"]["organic"]:
            clean_results.append({
                "title": item.get("title"),
                "snippet": item.get("snippet"),
                "url": item.get("url")
            })
            
    return clean_results

# Example Usage
if __name__ == "__main__":
    search_query = "latest developments in AI agents 2026"
    results = web_search_tool(search_query)
    
    print(f"--- Search Context for Query: '{search_query}' ---")
    for idx, res in enumerate(results, 1):
        print(f"\n[{idx}] {res['title']}")
        print(f"URL: {res['url']}")
        print(f"Snippet: {res['snippet']}")
```

---

## Documentation & Links

- [SERP API Features](https://apiserpent.com/serp-api)
- [Official API Documentation](https://apiserpent.com/docs)
- [Get 10 Free API Calls](https://apiserpent.com/)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
