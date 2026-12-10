FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PYTHONPATH=/app

WORKDIR /app

COPY chatbot/requirements.txt /app/chatbot/requirements.txt
RUN pip install --no-cache-dir -r /app/chatbot/requirements.txt \
    && python -m spacy download en_core_web_sm

COPY chatbot /app/chatbot
COPY hospital_api /app/hospital_api

# Pre-cache SentenceTransformer weights and train intent bundle at image build time
RUN python -c "from sentence_transformers import SentenceTransformer; SentenceTransformer('sentence-transformers/all-MiniLM-L6-v2')" \
    && python -m chatbot.training.train_intent

EXPOSE 8001

CMD ["uvicorn", "chatbot.app.main:app", "--host", "0.0.0.0", "--port", "8001"]
