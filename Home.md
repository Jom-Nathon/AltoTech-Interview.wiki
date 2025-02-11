# GitHub Wiki Home Page: AltoTech-Interview Application
Welcome to the AltoTech-Interview Application documentation! This wiki provides a comprehensive overview of the design, architecture, and specifications of the smart hotel system. Below is a summary of the key pages to help you navigate the project's structure and technical details.

## Chatbot Architecture
This section outlines the high-level design of the chatbot and a more detail RAG architecture. Learn how user input flows through the system, from database to response generation, and how third-party services (e.g., language models) are integrated.

## Database ER Diagram
Explore the Entity-Relationship (ER) Diagram to understand the application's data model. This page details the structure of tables (e.g., relational ER, historical ER, real time ER), ensuring efficient data storage and retrieval. Also contain detail on which database that was use.

## Functional Architecture
A breakdown of the functional layers of the chatbot and a rough overview of it's architecture and how the data connection point is set up.

## Functional Specification
This page defines the core features and capabilities of the chatbot, including:
* IoT Agent data structure and examples.
* Logging mechanism for easy debugging and observation.
* Database overview and example of how it looks like inside PGAdmin. Also contain PGAdmin default connections information.
* Detailing backend connection url endpoint and optional parameters that need to be pass.
* Chat bot specification and all the tools that chatbot have available.
* Frontend specification and example screenshot of actual usage of the frontend.

## Non‐Functional Specification
Covers the system qualities and constraints:

Description: Cover average message load per second through rabbitMQ, total size of application container and CPU usage.

Constrain: Contain system limitation and how this application specification if it were to be use in real production settings.

Scalability: Horizontal/vertical scaling strategies and the limitation.

## System Architecture
This section contain a bird's-eye view of the deployment environment, including:
* all IoT agent and datalogger
* database structure and how connection and where it is connected to.
* Django Backend with all API endpoint and the smaller initializing module that work to put starting data into relational database.
* Chat bot environment and how it is connected to Claude API endpoint and backend.
* PGAdmin integration
* Frontend environment

### Getting Started
Use the sidebar to navigate to detailed pages.
