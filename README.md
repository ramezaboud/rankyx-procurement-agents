# Rankyx Procurement Agents

A multi-agent system built with [CrewAI](https://www.crewai.com/) that automates the first stage of procurement. It takes a product request (here: an office coffee machine), searches Egyptian e-commerce stores, extracts prices and specs from product pages, and writes an HTML procurement report.

## Pipeline

```mermaid
flowchart LR
    A[Search Queries Agent] --> B[Search Agent<br/>Tavily]
    B --> C[Web Scraping Agent<br/>ScrapeGraphAI]
    C --> D[Report Agent<br/>HTML + Bootstrap]
```

| Agent | What it does | Output file |
|---|---|---|
| Search Queries Recommendation | Generates specific product search queries | `step_1_suggested_search_queries.json` |
| Search Engine | Searches amazon.eg, jumia.com.eg and noon.com | `step_2_search_results.json` |
| Web Scraping | Extracts price, stock status and specs | `step_3_scraping_results.json` |
| Report Author | Builds the procurement report | `step_4_procurement_report.html` |

## Reliability features

- **Guardrails:** the search and scraping tasks are rejected if the agent answers without calling its tool, which prevents made-up results.
- **Direct tool output:** tool results are passed on as the task output (`result_as_answer`), so the LLM does not rewrite the data.
- **Scraping fallback:** when direct scraping fails, Tavily reads the page and ScrapeGraphAI extracts the data from its text.
- **Page filtering:** only single-product URLs are kept.

## Tech stack

CrewAI, DeepSeek (via OpenRouter), Tavily, ScrapeGraphAI, AgentOps, Pydantic.

## Getting started

The notebook is written for **Google Colab** (it reads API keys from Colab Secrets).

1. Open `Rankyx_procurement_agents.ipynb` in Colab.
2. Add these keys in the Secrets panel and enable notebook access:

| Secret | Where to get it |
|---|---|
| `OPENROUTER_API_KEY` | [openrouter.ai](https://openrouter.ai/) (the DeepSeek model used here is paid) |
| `TAVILY_API_KEY` | [tavily.com](https://tavily.com/) |
| `SCRAPE_API_KEY` | [scrapegraphai.com](https://scrapegraphai.com/) |
| `AGENTOPS_API_KEY` | [agentops.ai](https://www.agentops.ai/) |

3. Run the install cell, then choose **Runtime > Restart session** (this avoids an `ImportError` caused by packages upgraded while already loaded).
4. Choose **Runtime > Run all**. The results are saved in `ai-agent-output/`.

To run outside Colab, install `requirements.txt` (Python 3.12 or 3.13) and replace `userdata.get(...)` with environment variables.

## Customizing

Edit the `inputs` in the run cell:

| Input | Meaning |
|---|---|
| `product_name` | Product to buy |
| `websites_list` | Stores mentioned to the query agent |
| `country_name` | Country the stores must sell in |
| `language` | Language of the search queries |
| `score_th` | Relevance threshold given to the search agent |

The searched domains and the minimum score are also set inside `search_engine_tool` and `is_product`, so change them there when adding a new store.

## Sample output

The [`sample_outputs/`](sample_outputs) folder holds the files from one run on 15 December 2026. The scraper checked 4 product pages and stopped after getting 3 prices:

| Product | Store | Price (EGP) |
|---|---|---|
| Philips 3300 (EP3347/90) | Amazon Egypt | 37,180 |
| De'Longhi Magnifica Evo (ECAM290.81.TB) | Noon | 39,003.20 |
| De'Longhi Magnifica Evo (ECAM290.81.TB) | Jumia | 50,999 |

Prices and availability change, so treat them as an example only.

## Limitations

- Some product pages cannot be read or have no price, depending on the store.
- Prices are extracted automatically and should be verified before purchasing.
- LLM output can vary between runs, and the report may not follow every instruction.
- The stores do not always offer the same model, so check model codes before comparing prices.
- The search step can return accessories along with coffee machines.
- The recommendation rank and notes in the scraping results are written by an LLM and can be wrong.
