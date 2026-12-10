FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PYTHONPATH=/app

WORKDIR /app

COPY hospital_api/requirements.txt /app/hospital_api/requirements.txt
RUN pip install --no-cache-dir -r /app/hospital_api/requirements.txt

COPY hospital_api /app/hospital_api
COPY chatbot/app/services/hospital_gateway.py /app/chatbot/app/services/hospital_gateway.py
COPY chatbot/__init__.py /app/chatbot/__init__.py
COPY chatbot/app/__init__.py /app/chatbot/app/__init__.py
COPY chatbot/app/services/__init__.py /app/chatbot/app/services/__init__.py

EXPOSE 8000

CMD ["uvicorn", "hospital_api.main:app", "--host", "0.0.0.0", "--port", "8000"]
