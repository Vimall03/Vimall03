<!-- Header -->
![](https://github.com/Vimall03/Portfolio-Template/blob/main/banner.png)<br>

## Vimal Murali

**Backend engineering & applied AI** · Bengaluru, India · [LinkedIn](https://www.linkedin.com/in/vimall03/)

I build backend services for AI applications at App Mastery. My work spans document retrieval, proposal generation and event-driven services on AWS.

Two questions guide my work on real-time assistants. When should the assistant stay silent? If a server fails halfway through a meeting, how can another one pick up where it left off?

## Selected projects

### [Meeting Intelligence](https://github.com/Vimall03/meeting-intelligence)

I built a Google Meet assistant that finds relevant files in Drive and Confluence, checks for existing Jira issues and drafts new tasks for approval. It uses separate thresholds for searching and drafting, and saves encrypted checkpoints so a replacement server can resume a session. The original demo cost about $0.33 per meeting hour in infrastructure and API calls.

[Decision evaluation](https://github.com/Vimall03/meeting-intelligence/blob/master/backend/jev_eval.py) · [Recovery tests](https://github.com/Vimall03/meeting-intelligence/blob/master/backend/tests/test_meeting_recovery.py) · [Backend test suite](https://github.com/Vimall03/meeting-intelligence/tree/master/backend/tests)

### [Audio Analytics Pipeline](https://github.com/Vimall03/audio-analytics-pipeline)

A FastAPI service queues audio uploads in Redis so Celery workers can process them asynchronously. Deepgram identifies speakers, RoBERTa classifies sentiment and PostgreSQL stores the transcript segments and timestamps.

### [SuperSync](https://github.com/Vimall03/SuperSync)

A service that synchronizes Google Sheets with PostgreSQL or MySQL.

### [Alimento](https://github.com/Vimall03/Alimento)

An open-source PHP and MySQL platform connecting home chefs with customers. I served as project administrator during GirlScript Summer of Code Extended 2024.

## Tools I use

| Area | Technologies |
| --- | --- |
| Backend | Python, TypeScript, SQL, FastAPI, Flask, Celery, WebSockets |
| Retrieval | Milvus, LlamaIndex, LangChain |
| Data | PostgreSQL, Redis, DynamoDB, MongoDB |
| Infrastructure | AWS CDK, Lambda, SQS, Docker, GitHub Actions |

I hold the AWS Certified AI Practitioner and AWS Certified Cloud Practitioner certifications. Outside work, I enjoy music production and hackathons.
