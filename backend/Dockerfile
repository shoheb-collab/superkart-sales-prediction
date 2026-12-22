FROM python:3.12-slim

# Set the working directory inside the container
WORKDIR /app

# Explicitly copy backend dependencies, Flask app, and serialized model into /app
COPY requirements.txt ./
COPY app.py superkart_model.joblib ./

# Install dependencies from the requirements file without using cache to reduce image size
RUN pip install --no-cache-dir -r requirements.txt

# Start the Flask application using Gunicorn on port 7860
CMD ["gunicorn", "-w", "1", "-b", "0.0.0.0:7860", "app:superkart_api"]
