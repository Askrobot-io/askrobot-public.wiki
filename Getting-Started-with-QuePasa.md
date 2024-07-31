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
* * `pages` (array): Each page object within the document must include:
* * * `language` (string): Two-character language code (e.g., "en" for English).
* * * `text` (string): The content of the page.
* * `title` (optional, string): The title of the document.
* * `keywords` (optional, string): Relevant keywords for search optimization.
* * `created_at` (optional, datetime): The original creation date of the document in ISO 8601 format.
* * `updated_at` (optional, datetime): The last update date of the document in ISO 8601 format.

* `ids` (array): Document identifiers, **required for the delete action**.