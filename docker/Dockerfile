FROM python:3.11-slim

RUN apt-get update && apt-get install -y \
    openjdk-17-jdk \
    wget \
    unzip \
    git \
    radare2 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /opt
RUN wget https://github.com/NationalSecurityAgency/ghidra/releases/download/Ghidra_11.1.2_build/ghidra_11.1.2_PUBLIC_20240807.zip \
    && unzip ghidra_11.1.2_PUBLIC_20240807.zip \
    && mv ghidra_11.1.2_PUBLIC ghidra \
    && rm ghidra_11.1.2_PUBLIC_20240807.zip

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY src ./src

ENTRYPOINT ["python", "-m", "src"]
