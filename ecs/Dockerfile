# Use official Python base image
FROM python:3.11-slim

# Set working directory inside containerr
WORKDIR /app

# Copy requirements first for caching
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the application code
COPY . .

# Optional: set environment variables
ENV PYTHONUNBUFFERED=1

# Command to run ETL script by default
CMD ["python", "etl.py"]
