# Flask RAG (Retrieval-Augmented Generation) Application

## Overview

This project is a Flask-based web application that integrates user authentication, document management, and a question-answering system using Retrieval-Augmented Generation (RAG). The application allows users to register, log in, upload documents, and ask questions based on the uploaded content.

## Features

### 1.User Authentication:
- Register new users with roles (admin, staff, user)
- Log in and generate JWT tokens for authenticated access.
- Log out functionality.

### 2.Document Management:
- Upload documents (files) to the server
- Retrieve document metadata (filename, URL, upload time)

### 3.Question-Answering System:
- Ask questions and receive answers based on the uploaded documents (mock implementation using Faker).

### 4.Database:
- PostgreSQL database for storing user and document information.

### 5.Authentication:
- JWT (JSON Web Tokens) for secure user authentication.

## Setup Instructions
### 1. Prerequisites
- Python 3.8 or higher.
- PostgreSQL installed and running.
- Docker (optional, for containerized deployment).
### 2. Install Dependencies
1. Clone the repository:
2. Create a virtual environment:

