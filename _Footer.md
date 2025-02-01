``app/``
    ``__init__.py          # Initializes the Flask app and configurations.``
    ``models.py            # Defines database models (User, Document, Embedding).``
    ``routes.py            # Defines API routes for authentication and document management.``
    ``services.py          # Contains business logic for authentication, document handling, and QA.``
    ``utils.py             # Utility functions for initializing the database and authentication.``
``ragenv/                  # Virtual environment or environment-specific configurations.``
``tests/                   # Unit tests for the application.``
    ``__init__.py``
    ``test_init.py         # Tests for app initialization.``
    ``test_models.py       # Tests for database models.``
    ``test_routes.py       # Tests for API routes.``
    ``test_services.py     # Tests for business logic.``
    ``test_utils.py        # Tests for utility functions.``
``.dockerignore           # Specifies files to ignore in Docker builds.``
``docker-compose.yml      # Defines multi-container Docker applications.``
``Dockerfile              # Instructions for building the Docker image.``
``readme.txt              # Project overview and setup instructions.``
``requirements.txt        # Lists Python dependencies.``
``run.py                  # Entry point to run the Flask application.``