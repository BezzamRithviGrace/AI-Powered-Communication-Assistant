# AI-Powered-Communication-Assistant
AI-Powered Communication Assistant
# AI‑Powered Communication Assistant — 4‑Day Hackathon Playbook

A complete, practical guide to ship a working prototype in 4 days: architecture, stack, setup, core algorithms, APIs, dashboard, prompts, evaluation, and a demo script.

---

## 0) Problem Recap

Modern orgs get hundreds/thousands of support emails daily. We need an assistant that:

* **Fetches** emails (IMAP/Gmail/Outlook)
* **Filters** by support‑like subjects (“Support”, “Query”, “Request”, “Help”)
* **Extracts** sender, subject, body, received time + **key info** (contacts, requirements, sentiment cues)
* **Categorizes** (Sentiment: Positive/Neutral/Negative) & **Prioritizes** (Urgent/Not urgent) via rules + ML
* **Generates** context‑aware **draft replies** (RAG + LLM), with empathy and product references
* **Queues & responds** to urgent first
* **Displays** everything on a clean dashboard with analytics

Deliverables in 4 days:

1. Working prototype
2. Demo‑ready dashboard
3. Short docs (arch + setup)

---

## 1) Architecture (High‑Level)

```
[ Email Provider(s) ]  ->  [ Ingestion Worker ]  ->  [ Filter + Parser ]
                                    |                     |
                                    v                     v
                              [ Queue (Redis) ]     [ DB (SQLite/Postgres) ]
                                    |                     |
                                    v                     v
                             [ NLP Pipeline ] <---- [ KB + Vector Store ]
                           (sentiment, urgency,        (RAG: FAISS)
                            NER, summary, intent)
                                    |
                                    v
                              [ LLM Responder ]
                                    |
                                    v
                             [ REST API (FastAPI) ]
                                    |
                                    v
                           [ Web Dashboard (Next.js) ]
```

### Recommended stack

* **Backend:** Python **FastAPI**, Celery/RQ for background jobs, **Redis** for queue
* **Email:** IMAP (imaplib), or Gmail API / Microsoft Graph
* **NLP:** Hugging Face (DistilBERT/BERT for sentiment or `pipeline`), **spaCy** for NER (contacts), keyword rules + small classifier for urgency; **OpenAI GPT** (responses, summaries) or open LLM (optional)
* **RAG:** FAISS/Chroma + embeddings (OpenAI or `sentence-transformers`)
* **DB:** SQLite (hackathon‑fast) or Postgres (robust)
* **Frontend:** **Next.js/React** + Tailwind + shadcn/ui + Recharts
* **Auth & Secrets:** OAuth (Gmail/Outlook) or app password; store secrets via `.env`
* **Packaging:** Docker + docker‑compose

---

## 2) Repository Layout

```
ai-comm-assistant/
├─ backend/
│  ├─ app.py                      # FastAPI app & routes
│  ├─ workers/
│  │  ├─ ingest.py                # IMAP/Gmail fetch
│  │  └─ process.py               # NLP + RAG + reply gen
│  ├─ nlp/
│  │  ├─ sentiment.py             # HF pipeline
│  │  ├─ urgency.py               # rules + classifier
│  │  ├─ ner_contacts.py          # spaCy extraction
│  │  ├─ summarize.py             # LLM/BART
│  │  └─ intent.py                # zero-shot / keyword
│  ├─ rag/
│  │  ├─ embed.py                 # embedder init
│  │  ├─ store.py                 # FAISS/Chroma helpers
│  │  └─ retrieve.py              # top‑k retrieval
│  ├─ models.py                   # SQLAlchemy ORM models
│  ├─ schemas.py                  # Pydantic schemas
│  ├─ prompts.py                  # response templates
│  ├─ priority.py                 # score + PQ helpers
│  ├─ deps.py                     # clients, settings
│  └─ db.py                       # session mgmt
├─ frontend/
│  ├─ app/                        # Next.js app router
│  ├─ components/                 # UI components
│  └─ lib/                        # API clients
├─ kb/                            # Markdown/PDF product docs
├─ scripts/
│  └─ seed_emails.py              # synth test data
├─ docker-compose.yml
├─ .env.example
└─ README.md
```

---

## 3) Data Model (ORM)

```python
# backend/models.py (SQLAlchemy)
from sqlalchemy import Column, Integer, String, Text, DateTime, Boolean, JSON, ForeignKey, Float
from sqlalchemy.orm import declarative_base, relationship
Base = declarative_base()

class Email(Base):
    __tablename__ = "emails"
    id = Column(Integer, primary_key=True)
    provider_id = Column(String, index=True)   # Message-ID/UID
    sender = Column(String, index=True)
    subject = Column(String, index=True)
    body = Column(Text)
    received_at = Column(DateTime, index=True)
    is_support = Column(Boolean, default=False)
    sentiment = Column(String)                 # positive/neutral/negative
    urgency = Column(String)                   # urgent/not_urgent
    priority_score = Column(Float, index=True)
    summary = Column(Text)
    intent = Column(String)
    meta = Column(JSON)                        # raw headers, etc.

class ExtractedInfo(Base):
    __tablename__ = "extracted_info"
    id = Column(Integer, primary_key=True)
    email_id = Column(Integer, ForeignKey("emails.id"), index=True)
    phones = Column(JSON)
    alt_emails = Column(JSON)
    requirements = Column(Text)
    sentiment_terms = Column(JSON)
    email = relationship("Email", backref="extractions")

class DraftReply(Base):
    __tablename__ = "draft_replies"
    id = Column(Integer, primary_key=True)
    email_id = Column(Integer, ForeignKey("emails.id"), index=True)
    reply_text = Column(Text)
    model = Column(String)
    created_at = Column(DateTime)
    status = Column(String, default="draft")  # draft/sent/edited

class Stats(Base):
    __tablename__ = "stats"
    id = Column(Integer, primary_key=True)
    date_bucket = Column(String, index=True)   # e.g., YYYY‑MM‑DD
    total = Column(Integer)
    resolved = Column(Integer)
    pending = Column(Integer)
    by_sentiment = Column(JSON)
    by_urgency = Column(JSON)
```

---

## 4) Prioritization Logic

A simple, transparent scoring formula (fast to implement, easy to demo):

**Urgency keywords** (case‑insensitive): `immediately, urgent, asap, critical, cannot access, down, blocked, failure, outage, refund today`.

**Priority score** (0–1):

```
score = 0.4 * urgency_signal + 0.2 * negative_sentiment + 0.2 * customer_tier + 0.2 * recency
```

* `urgency_signal` = 1 if any urgency keyword in subject/body else 0 (or sigmoid(freq))
* `negative_sentiment` = 1 if Negative, 0.5 if Neutral, 0 if Positive
* `customer_tier` = 1 (enterprise), 0.5 (paid), 0.2 (free) — derive from domain allowlist/map
* `recency` = normalized (now - received\_at)

Classify **Urgent** if `score >= 0.6`; else Not urgent. Use a **priority queue** that orders by `-score, received_at`.

---

## 5) NLP Pipeline (minimal, effective)

* **Sentiment:** HF `distilbert-base-uncased-finetuned-sst-2-english` (fast) → map to Positive/Negative; add threshold for Neutral via score band.
* **NER Contacts:** spaCy `en_core_web_sm` → extract PHONE/EMAIL (regex fallback for phone/email patterns).
* **Intent/Requirements:** keyword + zero‑shot (e.g., `facebook/bart-large-mnli`) with labels: *billing*, *login*, *bug*, *feature request*, *how‑to*, *refund*, *account access*.
* **Summary:** short 1–2 line LLM summary or BART summarizer.
* **RAG Retrieval:**

  * Ingest KB markdown/PDFs from `/kb`
  * Chunk (500–800 tokens, overlap 100)
  * Embed → FAISS index
  * For each email, retrieve top‑k (3–5) chunks using cosine similarity.

---

## 6) Prompting (LLM) — Draft Reply

System prompt (kept short, reliable):

```text
You are a professional, empathetic support agent for <Company>.
Write concise, actionable replies (120–220 words) unless a single sentence is sufficient.
If user is frustrated, acknowledge and reassure. Include steps, links (placeholders), and ticket references if provided.
Cite product names exactly. If info is missing, ask a single, clear question.
```

Template (fill with RAG + extracted info):

```text
Customer:
- Name/Email: {sender}
- Subject: {subject}
- Received: {received_at}
- Detected Sentiment: {sentiment}
- Detected Intent: {intent}
- Urgency: {urgency}

Email Body:
{body}

Relevant Knowledge:
{top_k_snippets}

Write a reply that:
1) Opens with empathy calibrated to sentiment,
2) Answers using the knowledge above,
3) Mentions the specific product or plan if present,
4) Gives the next steps and a simple checklist,
5) Offers a fallback or escalation path,
6) Signs off with agent + SLA.
```

Short empathy openers (use when Negative):

* “I’m sorry you’re running into this—let’s fix it right away.”
* “I understand how frustrating this can be; thanks for flagging it.”

---

## 7) Key Backend Snippets

### Email Ingestion (IMAP)

```python
# backend/workers/engest.py (typo intentional to show path; use ingest.py)
import imaplib, email, datetime
from email.header import decode_header
from .store import save_email

SUBJECT_TERMS = ["support", "query", "request", "help"]

def _decode(s):
    decoded, enc = decode_header(s)[0]
    return decoded.decode(enc or 'utf-8') if isinstance(decoded, bytes) else decoded

def fetch_imap(host, user, password):
    M = imaplib.IMAP4_SSL(host)
    M.login(user, password)
    M.select('INBOX')
    status, data = M.search(None, 'UNSEEN')
    for num in data[0].split():
        _, msg_data = M.fetch(num, '(RFC822)')
        msg = email.message_from_bytes(msg_data[0][1])
        subject = _decode(msg.get('Subject', '')) or ''
        sender = email.utils.parseaddr(msg.get('From'))[1]
        date = msg.get('Date')
        body = ""
        if msg.is_multipart():
            for part in msg.walk():
                if part.get_content_type() == 'text/plain':
                    body += part.get_payload(decode=True).decode(errors='ignore')
        else:
            body = msg.get_payload(decode=True).decode(errors='ignore')
        is_support = any(t in subject.lower() for t in SUBJECT_TERMS)
        if is_support:
            save_email(provider_id=msg.get('Message-ID'), sender=sender, subject=subject, body=body, date=date)
    M.logout()
```

### NLP Orchestration

```python
# backend/workers/process.py
from ..nlp.sentiment import detect_sentiment
from ..nlp.urgency import detect_urgency
from ..nlp.ner_contacts import extract_contacts
from ..nlp.intent import detect_intent
from ..nlp.summarize import summarize
from ..rag.retrieve import retrieve_chunks
from ..priority import score_email
from ..prompts import render_reply

def process_email(email):
    sent = detect_sentiment(email.body)
    urg = detect_urgency(email.subject + "\n" + email.body)
    info = extract_contacts(email.body)
    intent = detect_intent(email.body)
    summ = summarize(email.body)
    topk = retrieve_chunks(email.body)
    score = score_email(sent, urg, email)
    draft = render_reply(email, sent, urg, intent, topk)
    # persist all fields + draft reply
```

### Urgency (rules + tiny classifier optional)

```python
# backend/nlp/urgency.py
import re
URGENT_WORDS = [r"immediately", r"urgent", r"asap", r"critical", r"cannot access", r"down", r"blocked", r"outage", r"failure", r"refund today"]
pat = re.compile(r"|".join(URGENT_WORDS), re.I)

def detect_urgency(text: str) -> str:
    return "urgent" if pat.search(text or "") else "not_urgent"
```

### Contacts extraction (regex + spaCy)

```python
# backend/nlp/ner_contacts.py
import re
EMAIL_RE = re.compile(r"[\w\.-]+@[\w\.-]+\.[a-zA-Z]{2,}")
PHONE_RE = re.compile(r"\+?\d[\d\s\-]{7,}\d")

def extract_contacts(text: str):
    return {
        "alt_emails": list(set(EMAIL_RE.findall(text or ""))),
        "phones": list(set(PHONE_RE.findall(text or "")))
    }
```

### Priority score

```python
# backend/priority.py
from datetime import datetime, timezone

def score_email(sentiment: str, urgency: str, email) -> float:
    urgency_signal = 1.0 if urgency == 'urgent' else 0.0
    neg = 1.0 if sentiment == 'negative' else 0.5 if sentiment == 'neutral' else 0.0
    tier = 0.5  # TODO: lookup by domain
    recency = max(0.0, min(1.0, 1 - (datetime.now(timezone.utc) - email.received_at).total_seconds()/86400))
    score = 0.4*urgency_signal + 0.2*neg + 0.2*tier + 0.2*recency
    email.priority_score = score
    email.urgency = 'urgent' if score >= 0.6 else 'not_urgent'
    return score
```

### RAG Retrieval

```python
# backend/rag/retrieve.py
from .store import vector_store

def retrieve_chunks(query: str, k: int = 4):
    return vector_store.similarity_search(query, k=k)
```

### Prompt render

```python
# backend/prompts.py
from datetime import datetime

def render_reply(email, sentiment, urgency, intent, snippets):
    kb = "\n\n".join([s.text for s in snippets])
    system = (
        "You are a professional, empathetic support agent. "
        "Be concise (120–220 words). Acknowledge frustration when negative. "
        "Use the knowledge provided. Ask one clarifying question only if needed."
    )
    user = f"""
Customer: {email.sender}\nSubject: {email.subject}\nReceived: {email.received_at}\nSentiment: {sentiment}\nUrgency: {urgency}\nIntent: {intent}\n\nEmail Body:\n{email.body}\n\nRelevant Knowledge:\n{kb}\n\nWrite the reply now.
"""
    # call LLM of choice here
    return {"system": system, "user": user}
```

---

## 8) REST API (FastAPI)

```python
# backend/app.py
from fastapi import FastAPI, Depends
from models import Email, DraftReply

app = FastAPI()

@app.get("/emails")
def list_emails(q: str | None = None, sentiment: str | None = None, urgency: str | None = None):
    # filter + order by priority_score desc
    ...

@app.get("/emails/{email_id}")
def get_email(email_id: int):
    ...

@app.post("/emails/{email_id}/reply")
def generate_reply(email_id: int):
    # trigger background job to (re)generate
    ...

@app.post("/emails/{email_id}/send")
def send_reply(email_id: int, body: str):
    # send via SMTP/Graph/Gmail API
    ...

@app.get("/analytics/overview")
def analytics_overview():
    # counts in last 24h, resolved, pending, by sentiment/urgency
    ...
```

---

## 9) Dashboard (Next.js)

**Pages**

* **Inbox** (default): table/list of filtered emails with chips for **Sentiment**, **Urgency**, **Score**, received time; search + filters; pagination
* \*\*Email Det
Generate this as a git hub repository
