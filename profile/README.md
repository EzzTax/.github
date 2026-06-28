# EzzTax

# PLEASE REMEMBER THAT THE VISION OF THIS APP IS SUBJECT TO CHANGE. AS OF RIGHT NOW, OUR TOP PRIORITY IS CREATING THE VECTOR DB AND OPTIMIZING THE SEARCH ENGINE, SO THAT IT'S GONNA BE EASIER FOR US TO TEST IT ON SOMEONE AND GET EXACTLY WHAT THEY WANT TO DO WITH THIS VECTORIZED TAX DOCS.

**AI-powered tax regulation resolver for Indonesian tax professionals.**

EzzTax answers complex tax case questions by reasoning over the full hierarchy of DJP regulations — PMK, PER, SE, KEP — with inline citations and real-time validity status for every rule referenced.

---

## The Problem

Finding a regulation is solved. Understanding how it applies to a specific case is not.

Tax consultants today spend 1–3 hours per case manually cross-referencing DJP documents, checking whether rules are still active, and tracing how PMKs relate to their implementing PERs and SEs. No existing tool answers the question *"does this transaction trigger PPN and PPh 23 simultaneously?"* with a cited, traceable answer.

EzzTax is built to do exactly that.

---

## How It Works

```
User describes a tax case in natural language
        ↓
System retrieves relevant regulations from vectorized DJP database
        ↓
Reasoning layer traces the regulatory hierarchy (UU → PP → PMK → PER → SE)
        ↓
Answer is returned with inline citations + validity status per regulation cited
```

---

## Repositories

| Repo | Description |
|------|-------------|
| [`EzzTax_Scraper`](https://github.com/EzzTax/EzzTax_Scraper) | Scraper pipeline — discovers and fetches all DJP regulation documents, builds the raw fetch layer |
| [`EzzTax`](https://github.com/EzzTax/EzzTax) | Core application — processing pipeline, vector store, reasoning layer, and product UI |

---

## Status

Early development. Currently building the data foundation.

- [x] Project scoping & product specification
- [x] Database schema & scraper specification
- [ ] Scraper implementation
- [ ] Processing pipeline (relation extraction, chunking, embedding)
- [ ] Reasoning layer & hallucination guard
- [ ] Product UI

---

## Built With

Python · DJP Open Data · Vector Search · LLM Reasoning

---

*Indonesia · Private*
