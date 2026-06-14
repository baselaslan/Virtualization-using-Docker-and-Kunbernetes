# syntax=docker/dockerfile:1

FROM python:3.9-slim-buster

# Set up working directory
RUN mkdir /code
WORKDIR /code

# Update system 
RUN apt-get update && rm -rf /var/lib/apt/lists/*

# Gather requirements and install them via pip/
COPY requirements.txt ./
RUN python3.9 -m pip install --no-cache-dir -r requirements.txt

# Copy environment to the working directory
COPY . /code/
RUN chmod +x -R /code/

# Run the executor script
ENTRYPOINT [ "python" ]
CMD ["main.py" ]