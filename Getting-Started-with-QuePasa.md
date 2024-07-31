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


