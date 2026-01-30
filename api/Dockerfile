# Përdorim imazhin bazë Python
FROM python:3.11-slim

# Vendosim direktorinë e punës
WORKDIR /app

# Kopjojmë file-t e projektit
COPY app.py .
COPY requirements.txt .

# Instalojmë dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Ekzekutojmë aplikacionin
CMD ["python", "app.py"]
