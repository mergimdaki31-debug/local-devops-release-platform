# Përdorim imazhin bazë Python
FROM python:3.11-slim

# Vendosim direktorinë e punës
WORKDIR /app

# Kopjojmë requirements (nëse ke) dhe app.py
COPY app.py .

# Instalojmë dependencies nëse ka
# RUN pip install -r requirements.txt

# Ekzekutojmë aplikacionin
CMD ["python", "app.py"]
