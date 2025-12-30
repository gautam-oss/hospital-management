FROM python:3.12-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Wait for DB to be ready usually handled by scripts, 
# but for simplicity we just run runserver binding to 0.0.0.0
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]