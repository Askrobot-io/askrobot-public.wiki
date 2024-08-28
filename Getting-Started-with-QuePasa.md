# Getting Started with QuePasa

## Introduction

Welcome to the QuePasa Developer Documentation. QuePasa offers RAG (Retriever-Augmented Generation) as a Service, enabling the integration of advanced search and answer generation capabilities directly into your applications. This guide will walk you through the essential steps to integrate QuePasa's APIs, from obtaining your API credentials to implementing the search and RAG functionalities.

Getting started with QuePasa involves three major steps:

1. Getting access credentials
1. Uploading the data sets you want to search or generate answers from, using our document upload API.
1. Using Search APIs to retrieve ranked documents or use the RAG API to generate coherent, contextually relevant natural language answers based on your data.

## Obtaining API Credentials

To access QuePasa's APIs, you need two key pieces of information: an authorization token and a client identifier (client_id). These credentials are needed for authenticating and making your API requests.

### Steps to Obtain Credentials

1. Fill out the [API Access Request Form](https://forms.gle/1QUfUv9b8tDxBDBr9).
1. Upon approval, you will receive your `auth_token` and `client_id` via email. Check your inbox (and possibly your spam folder) for this information.

_Please ensure that you keep these credentials secure and do not share them publicly to prevent unauthorized access to your account._

## Uploading Documents

To populate your instance with the necessary data for search and RAG functionalities, use the document upload API endpoint. This section details the required and optional fields for the API request, allowing you to customize the data handling according to your needs

**Note:** Automatic chunking of documents is currently only supported for raw text, HTML or Markdown documents. For other types of documents please either convert to formats above, or perform manual chunking and upload as raw chunks via the `pages` array in API. More formats with auto-chunking is coming in future releases 

### Endpoint

POST: `https://askrobot-functions.azurewebsites.net/api/data`

### Required Headers

```
Content-Type: application/json
Authorization: Bearer <YOUR TOKEN>
```

### Request Body Format

The JSON document for the request body contains several fields:

* `client` (string): Your unique CLIENT_ID provided during the credentialing process.

* `action` (string): Specifies the type of operation:
* * `"upsert"`: Inserts new documents or updates existing ones based on the id.
* * `"replace"`: Replaces all documents in your domain with the provided documents.
* * `"delete"`: Removes documents identified by their ids.

* `documents` (array): A list of documents to upload or modify, **applicable for upsert and replace actions**. Each document object includes:
* * `id` (string): Unique identifier for the document.
* * `url` (string): Link to the document's original location, used in RAG outputs for reference.

***You can have two options: to upload chunks (as an array) or to upload whole document itself — we do chunking in the latter case.***

**To send chunks**
* * `pages` (array): Each page object within the document represents a chunk of the document. Each chunk must include:
* * * `language` (string): Two-character language code (e.g., "en" for English). **Required field. It is important to properly set the language.**
* * * `text` (string): The content of the chunk.

**To send documents — it is only supported for now for raw text, HTML or markdown**
* * `text` (string): Raw text.
* * `html` (string): Raw HTML.
* * `markdown` (string): Raw markdown.
* * `language` (string): Two-character language code (e.g., "en" for English) **Required field. It is important to properly set the language.**

*Optional fields*

* * 'domain' (optional, string): The name of a group of documents. By default, if the field is left empty, the domain name is "default".
* * `title` (optional, string): The title of the document.
* * `keywords` (optional, string): Relevant keywords for search optimization.
* * `created_at` (optional, datetime): The original creation date of the document in ISO 8601 format.
* * `updated_at` (optional, datetime): The last update date of the document in ISO 8601 format.

* `ids` (array): Document identifiers, **required for the delete action**.

### Example code

Here’s a Python example demonstrating how to upload documents using the document upload endpoint:

```python
import requests

# API Endpoint and Client Information
DOC_UPLOAD_API_ENDPOINT = "https://askrobot-functions.azurewebsites.net/api/data"
CLIENT_ID = "saas_your_client_id"
ACCESS_TOKEN = "YOURTOKEN"

# API POST Request
response = requests.post(
    DOC_UPLOAD_API_ENDPOINT,
    headers={
        'Content-Type': 'application/json',
        'Authorization': f'Bearer {ACCESS_TOKEN}',
    },
    json={
        'client': CLIENT_ID,
        'action': "upsert",
        'documents': [
            {
                'id': "test-1",
                'url': "https://example.com/",
                'text': "Hello, world!",
                'language': "en"
            },
        ]
    },
)
```

### Monitoring Document Upload Progress

After uploading documents using the API, you receive a batch_id which is crucial for tracking the processing status of your upload batch. This ID is returned in the response of the upload call. You may want to save the `batch_id` for further reference.

#### Retrieve batch_id from the Upload Response

```python
batch_id = response.json()['data']['batch_id']
```

#### Check the Status of Your Batch

Processing the uploaded data can take some time as the system optimizes search capabilities for your specific dataset. Use the following API call to check the status of your batch:

```python
response = requests.get(
    DOC_UPLOAD_API_ENDPOINT + f"?client={CLIENT_ID}&batch_id={batch_id}",
    headers = {
        'Content-Type': 'application/json',
        'Authorization': f'Bearer {ACCESS_TOKEN}',
    },
)

response.json()
```

#### Response Example

```python
{'status': 'Batch state: backlog'}
```

#### Possible Batch States

* `backlog`: Your batch is queued and waiting for processing.
* `in_progress`: Your batch is currently being processed.
* `done`: Processing is complete, and the data is now ready for querying through the search or RAG API.

The processing time can vary, often taking a few hours. Please periodically check the status until it reaches "done" before proceeding to use the search or RAG APIs with this data.

The extended processing time is necessary as the system optimizes its search algorithms to navigate through your uploaded data as effectively as possible.

## Searching or Generating RAG Answers on Your Data

Once your data batch has been processed and is ready, you can use the provided APIs to either search through your data or generate natural language answers using the RAG functionality.

### Endpoint and Basic Setup

The endpoint for both search and RAG functionalities is different from the data upload endpoint:
```python
API_ENDPOINT = 'https://askrobot.azurewebsites.net'
```

### Example Code for API Calls

Here is how you can structure your API calls to either search through your data or generate answers

```python
import requests
import json

# API Endpoint and Token
ACCESS_TOKEN = "YOUR_ACCESS_TOKEN"
CLIENT_ID = "YOUR_CLIENT_ID"

response = requests.post(
    API_ENDPOINT,
    headers={
        'Content-Type': 'application/json',
        'Authorization': f'Bearer {ACCESS_TOKEN}',
    },
    json={
        'api': True, 
        'engine': "answer",  # Use "answer" for RAG, "search" for searching
        'client': CLIENT_ID,
        'question': "What's the meaning of life?",  # Your natural language query
    },
)

# Print the raw response and processed data
print(response.text)
response_json_full = json.loads(response.text)
print(response_json_full['data']['markdown'])
```

Key Fields

* `engine` (string): Determines the operation type.
* * `"search"`: Conducts a search through your data, returning the best-ranked chunks that match the query.
* * `"answer"`: Uses the RAG functionality to generate a natural language response based on the most relevant chunks of your data.

This straightforward approach allows you to leverage the full capabilities of QuePasa's search and answer generation after your data is ready for use. 

## Discord Bot

### QuePasa is also available via Discord bot. It's easy to use!

1) Join the server https://discord.gg/VzRnd8Gd
2) Open DM messages with QuePasa Bot 
3) Use `/start` command to register. 
4) Send files to the bot as plain messages. Only `.txt`, `.md` and `.html` files are supported. You can select multiple files for sending. You can send them in multiple messages.
5) Once all the files have been sent to the bot — begin processing them by using `/process` command. You can then check status using the same `/process` command. 
6) As files get processed, you can use `/ask <question>` command to ask questions and get answers based on your data right away.

## Your Feedback Is Invaluable

Feedback is crucial for us. If you encounter any issues, have suggestions, or need further assistance, please do not hesitate to contact us. You can reach out through several channels: reply to the email with your access token, contact the person who initially approached you, or send us an email at hello@quepasa.ai. Your input is invaluable to us and helps improve our service to better meet your needs.