# Getting Started with QuePasa

## Introduction

Welcome to the QuePasa Developer Documentation. QuePasa offers RAG (Retriever-Augmented Generation) as a Service, enabling the integration of advanced search and answer generation capabilities directly into your applications. This guide will walk you through the essential steps to integrate QuePasa's APIs, from obtaining your API credentials to implementing the search and RAG functionalities.

Getting started with QuePasa involves three major steps:

1. Getting access credentials
1. Uploading the data sets you want to search or generate answers from, using our document upload API.
1. Using Search APIs to retrieve ranked documents or use the RAG API to generate coherent, contextually relevant natural language answers based on your data.

## Obtaining API Credentials

To access QuePasa's APIs, you need an authorization token. It contains a client identifier (client_id) and the token itself (`<CLIENT_ID>:<TOKEN>`). This credential is required for authenticating and making your API requests.

### Steps to Obtain Credentials

1. Join our Discord server [https://discord.gg/M9RB4cRDAt](https://discord.gg/M9RB4cRDAt)
3. Upon joining, the QuePasa Bot will send you a direct message with instructions.
2. Use the `/start` command to sign up and receive API credentials.
4. **Note**: You can further use the QuePasa Bot as the GUI for your API ([see here](#discord-bot)), as well as Discord server for support (use **#support** channel) 

_Please ensure that you keep these credentials secure and do not share them publicly to prevent unauthorized access to your account._

## Python SDK
```
pip install quepasa
```
See docs: https://github.com/askrobot-io/quepasa-python

## Google Colab
For your convenience, the complete code is available as Colab Notebook.

https://colab.research.google.com/drive/1SvkS7821Q5HJR5qoqZWGqMoGW-jHKTdB?usp=sharing

Make sure to fill in the `quepasa_token` in the Secrets tab.

## Uploading Documents

To populate your instance with the necessary data for search and RAG functionalities, use the document upload API endpoint. This section details the required and optional fields for the API request, allowing you to customize the data handling according to your needs

**Note:** Automatic chunking of documents is currently only supported for raw text, HTML or Markdown documents. For other types of documents please either convert to formats above, or perform manual chunking and upload as raw chunks via the `pages` array in API. More formats with auto-chunking is coming in future releases 

### Endpoint

POST: `https://api.quepasa.ai/api/v1/upload/data`

### Required Headers

```
Content-Type: application/json
Authorization: Bearer <YOUR ACCESS TOKEN>
```

### Request Body Format

The JSON document for the request body contains several fields:

* `action` (string): Specifies the type of operation:
* * `"upsert"`: Inserts new documents or updates existing ones based on the id.
* * `"replace"`: Replaces all documents in your domain with the provided documents.
* * `"delete"`: Removes documents identified by their ids.
* * `"reset"`: Remove all documents.
* * `"list"`: List all document ids.

***By default all operations are done in the `domain` = "default" (see optional fields).***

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

* * `domain` (optional, string): The name of a group of documents. By default, if the field is left empty, the domain name is "default".
* * `title` (optional, string): The title of the document.
* * `keywords` (optional, string): Relevant keywords for search optimization.
* * `created_at` (optional, datetime): The original creation date of the document in ISO 8601 format.
* * `updated_at` (optional, datetime): The last update date of the document in ISO 8601 format.

* `ids` (array): Document identifiers, **required for the delete action**.

### Example code

Here’s a Python example demonstrating how to upload documents using the document upload endpoint:

```python
import requests

# API Endpoint and Token
DATA_API_ENDPOINT = "https://api.quepasa.ai/api/v1/upload/data"
ACCESS_TOKEN = "YOUR_ACCESS_TOKEN"

# API POST Request
response = requests.post(
    DATA_API_ENDPOINT,
    headers={
        'Content-Type': 'application/json',
        'Authorization': f'Bearer {ACCESS_TOKEN}',
    },
    json={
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

### Example code 2

Here’s a Python example demonstrating how to reset documents:

```python
import requests

# API Endpoint and Token
DATA_API_ENDPOINT = "https://api.quepasa.ai/api/v1/upload/data"
ACCESS_TOKEN = "YOUR_ACCESS_TOKEN"

# API POST Request
response = requests.post(
    DATA_API_ENDPOINT,
    headers={
        'Content-Type': 'application/json',
        'Authorization': f'Bearer {ACCESS_TOKEN}',
    },
    json={
        'action': "reset",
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
import requests

# API Endpoint and Token
DATA_API_ENDPOINT = "https://api.quepasa.ai/api/v1/upload/data"
ACCESS_TOKEN = "YOUR_ACCESS_TOKEN"

response = requests.get(
    DOC_UPLOAD_API_ENDPOINT + f"?batch_id={batch_id}",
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

```python
{'status': 'Batch state: done', 'domain': 'test-text', 'processed_ids': ['test-7', 'test-6']}
```

#### Check the Document

```python
import requests

# API Endpoint and Token
DATA_API_ENDPOINT = "https://api.quepasa.ai/api/v1/upload/data"
ACCESS_TOKEN = "YOUR_ACCESS_TOKEN"

response = requests.get(
    DATA_API_ENDPOINT + f"?domain={domain}&id={doc_id}",
    headers = {
        'Content-Type': 'application/json',
        'Authorization': f'Bearer {ACCESS_TOKEN}',
    },
)

response.json()
```

#### Response Example

```python
{'status': 'OK',
 'data': {'id': 'test-7',
  'url': 'https://example.com/test-7/',
  'domain': 'test-text',
  'updated_at': '2024-08-28T17:35:37Z',
  'title': '',
  'keywords': '',
  'pages': [{'text': "School-Age Kids Growth & Development\nDevelopmental Milestones and Your 8-Year-Old Child8-Year-Olds Are Expanding Their Worlds\nBy Katherine Lee | Reviewed by Joel Forman, MDUpdated February 10, 2018Share Pin Email\nPrint\nEight-year-olds are becoming more confident about themselves and who they are.\nAt age 8, your child will likely have developed some interests and hobbies and will know what he or she likes or doesn't like.\nAt the same time, children this age are learning more about the world at large and are also better able to navigate social relationships with others more independently, with less guidance from parents.",
    'keywords': '',
    'language': 'en'},
   {'text': 'At the same time, children this age are learning more about the world at large and are also better able to navigate social relationships with others more independently, with less guidance from parents.\nAt home, 8-year-olds are able to tackle more complicated household chores and take on more responsibility for taking care of themselves, even helping out with younger siblings.\nIn general, according to the CDC, these are some changes you may see in your child:\nShows more independence from parents and family.\nStarts to think about the future.\nUnderstands more about his or her place in the world.\nPays more attention to friendships and teamwork.\nWants to be liked and accepted by friends.1 Behavior and Daily Routines\nFabrice Le\nRouge/Getty Images\nThe 8-year-old\'s behavior and daily routines are shaped by the child\'s taste, interests, and personality.\nParents and other significant adults in the child\'s life should keep in mind the importance of being good role models since this is a time when children are figuring out the world and who they are and how they fit into it.\nAt this age, your child may get involved with more complex social activities and behaviors that help define his or her sense of self.\nEffective discipline techniques at this age include continuing to praise good behavior, focusing your child\'s efforts, what they can do and change, rather than innate traits (such as "you are smart").\nSet up and enforce consistent rules.\nDiscipline should be aimed at guiding your child rather than punishing.\nFollow it with a discussion with your child about what she could do differently next time.\nYour 8-year-old can do more self-care in regards to hygiene and may begin to want to be part of deciding what the family eats.\nYou might begin to give your child chores to contribute to the maintenance of the household and an allowance to begin to learn to manage money.\nAt this age, your child still needs 10 to 11 hours of sleep per night.2 Physical Development\nImage Source/Getty Images',
    'keywords': '',
    'language': 'en'}],
  'languages': ['en'],
  'created_at': '2024-08-28T17:35:37Z'}}
```

#### Possible Batch States

* `backlog`: Your batch is queued and waiting for processing.
* `in_progress`: Your batch is currently being processed.
* `done`: Processing is complete, and the data is now ready for querying through the search or RAG API.

The processing time can vary, often taking a few hours. Please periodically check the status until it reaches "done" before proceeding to use the search or RAG APIs with this data.

The extended processing time is necessary as the system optimizes its search algorithms to navigate through your uploaded data as effectively as possible.

## Uploading Files

Supported formats: pdf, doc, docx, ppt, pptx.

*Optional fields*

* * `language` (optional, string): Two-character language code (e.g., "en" for English). If the language is not specified, it will be detected automatically.
* * `domain` (optional, string): The name of a group of documents. By default, if the field is left empty, the domain name is "default".

```python
import requests

# API Endpoint and Token
DATA_API_ENDPOINT = "https://api.quepasa.ai/api/v1/upload/data"
ACCESS_TOKEN = "YOUR_ACCESS_TOKEN"

with open('path-to-your-file.pdf', 'rb') as f:
    response = requests.post(
        DATA_API_ENDPOINT,
        headers = {
            'Authorization': f'Bearer {ACCESS_TOKEN}',
        },
        data = {
            # Optional:
            # 'domain': "default",
            # 'language': "en",
        },
        files = {
            'file': f
        }
    )
```

## Searching or Generating RAG Answers on Your Data

Once your data batch has been processed and is ready, you can use the provided APIs to either search through your data or generate natural language answers using the RAG functionality.

### Endpoint and Basic Setup

The endpoint for both search and RAG functionalities is different from the data upload endpoint:
```python
RETRIEVE_API_ENDPOINT = 'https://api.quepasa.ai/api/v1/retrieve'
```

### Example Code for API Calls

Here is how you can structure your API calls to either search through your data or generate answers

```python
import requests

# API Endpoint and Token
RETRIEVE_API_ENDPOINT = 'https://api.quepasa.ai/api/v1/retrieve'
ACCESS_TOKEN = "YOUR_ACCESS_TOKEN"

response = requests.post(
    RETRIEVE_API_ENDPOINT,
    headers={
        'Content-Type': 'application/json',
        'Authorization': f'Bearer {ACCESS_TOKEN}',
    },
    json={
        'engine': "answer",  # Use "answer" for RAG, "search" for searching
        'question': "What is LLM?",  # Your natural language query

        # Optional:
        # 'user_info': {
        #     'id': 'replace-with-some-user-id'
        # }
    },
)

# Print the raw response and processed data
response_json_full = response.json()
print(response_json_full['data']['markdown'])
```

Key Fields

* `engine` (string): Determines the operation type.
* * `"search"`: Conducts a search through your data, returning the best-ranked chunks that match the query.
* * `"answer"`: Uses the RAG functionality to generate a natural language response based on the most relevant chunks of your data.

This straightforward approach allows you to leverage the full capabilities of QuePasa's search and answer generation after your data is ready for use. 

#### Results
```
{'answer': "LLM stands for Large Language Model. It is a computational model capable of language generation and other natural language processing tasks. LLMs are artificial neural networks that learn from vast amounts of text data during training [1].\n\nKey characteristics of LLMs include:\n\n1. They use transformer-based architecture for efficient processing of large-scale text data.\n2. They can be fine-tuned for specific tasks or guided by prompt engineering.\n3. They acquire predictive power regarding syntax, semantics, and ontologies in human language.\n4. They may inherit inaccuracies and biases from their training data [1].\n\nNotable examples of LLMs include OpenAI's GPT series, Google's Gemini, Meta's LLaMA, IBM's Granite, Anthropic's Claude, and Mistral AI's models [1].",

 'links': {'1': {'id': '--CLIENT_ID--:llm',
   'date': '2024-09-02T09:53:58Z',
   'url': 'https://en.wikipedia.org/wiki/Large_language_model',
   'title': 'Large language model'}},

 'markdown': "LLM stands for Large Language Model\\. It is a computational model capable of language generation and other natural language processing tasks\\. LLMs are artificial neural networks that learn from vast amounts of text data during training [\\[🌐Large language model\\]]([https://en\\.wikipedia\\.org/wiki/Large\\_language\\_model)\\.\n\nKey](https://en//.wikipedia//.org/wiki/Large//_language//_model)//n/nKey) characteristics of LLMs include:\n\n1\\. They use transformer\\-based architecture for efficient processing of large\\-scale text data\\.\n2\\. They can be fine\\-tuned for specific tasks or guided by prompt engineering\\.\n3\\. They acquire predictive power regarding syntax, semantics, and ontologies in human language\\.\n4\\. They may inherit inaccuracies and biases from their training data [\\[🌐Large language model\\]]([https://en\\.wikipedia\\.org/wiki/Large\\_language\\_model)\\.\n\nNotable](https://en//.wikipedia//.org/wiki/Large//_language//_model)//n/nNotable) examples of LLMs include OpenAI's GPT series, Google's Gemini, Meta's LLaMA, IBM's Granite, Anthropic's Claude, and Mistral AI's models [\\[🌐Large language model\\]]([https://en\\.wikipedia\\.org/wiki/Large\\_language\\_model)\\](https://en//.wikipedia//.org/wiki/Large//_language//_model)//).",

 'labeled_links': {'1': {'url': 'https://en.wikipedia.org/wiki/Large_language_model',
   'label': '🌐Large language model'}}}
```

Key Fields

* `answer` (string): The answer generated by the API or engine in response to the query.
* `links` (object): This field contains information about references used in the generated answer. Each link is provided as an object, where the id, date, url, and title describe the specific reference.
* `markdown` (string): The answer in a markdown format. It includes links with markdown syntax to make the output more readable when rendered.
* `labeled_links` (object): This field contains information about references used in the generated answer in markdown format.

## Discord Bot

### QuePasa is also available via Discord bot. It's easy to use!

1) Join our server https://discord.gg/M9RB4cRDAt
2) Open DM messages with QuePasa Bot 
3) Use `/start` command to register. 
4) Send files to the bot as plain messages. Files supported: `.txt`, `.md`, `.html`, `.pdf`, `.docx`, `.xlsx (no formulas)`, `.pptx`. You can select multiple files for sending. You can send them in multiple messages.
5) Once all the files have been sent to the bot — begin processing them by using `/process` command. You can then check status using the same `/process` command. 
6) As files get processed, you can use `/ask <question>` command to ask questions and get answers based on your data right away.

## Setup Telegram Bot

### Chat with you data using Telegram

1) Open https://t.me/BotFather
2) Run `/newbot`, and follow instructions to receive access token
3) Setup bot via API call:

```python
import requests

# API Endpoint and Token
ACCESS_TOKEN = "YOUR_ACCESS_TOKEN"
DATA_API_ENDPOINT = "https://api.quepasa.ai/api/v1/upload/data"

response = requests.post(
    DATA_API_ENDPOINT,
    headers={
        'Content-Type': 'application/json',
        'Authorization': f'Bearer {ACCESS_TOKEN}',
    },
    json={
        'action': "telegram",
        'token': TELEGRAM_ACCESS_TOKEN, # Token from @BotFather
        'commands': {
            'start': {
                'name': "Bot info",
                'message': "Hello, this is bot for my data",
            },
            'ask': {
                'name': "Ask a question",
                'message': "Ask any question",
            },
        },
    },
)
```

## Your Feedback Is Invaluable

Feedback is crucial for us. If you encounter any issues, have suggestions, or need further assistance, please do not hesitate to contact us. Please provide feedback in the Discord channel **#feedback**, or by sending a DM to admins. Your input is invaluable to us and helps improve our service to better meet your needs.