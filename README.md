# mini-RAG

This is a minimal implementation of a Retrieval-Augmented Generation (RAG) system for question answering.

## Requirements

* Python 3.8 or later

## Install Python using Miniconda

1. Download and install Miniconda from the [official documentation](https://docs.anaconda.com/free/miniconda/#quick-command-line-install).

2. Create a new environment using the following command:

```bash
conda create -n mini-rag python=3.8
```

3. Activate the environment:

```bash
```conda activate mini-rag-app


### (Optional) Setup your command line interface for better readability

```bash
export PS1="\\[\033[01;32m\\]\u@\h:\w\n\\[\033[00m\\]\\$ "
```

## Installation

### Install the required packages

```bash
$ pip install -r ./src/requirements.txt
```

### Setup the environment variables

Copy the example environment file:

```bash
cp .env.example .env
```

Set the value of `OPENAI_API_KEY` in the `.env` file.

For example:

```env
OPENAI_API_KEY=your_openai_api_key
```

## Run the FastAPI Server

Start the FastAPI server using Uvicorn:

```bash
uvicorn src.main:app --reload --host 0.0.0.0 --port 5000
```

The API will be available at:

```text
http://localhost:5000
```

## POSTMAN Collection

Download the Postman collection from:

[`assets/mini-rag-app.postman_collection.json`](assets/mini-rag-app.postman_collection.json)
