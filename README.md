# Makovka

A Django project with Tailwind CSS and Prettier setup.

## Prerequisites

- Python 3.9+
- Node.js & npm

## Installation

1.  **Set up the Python virtual environment:**

    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```

2.  **Install Python dependencies:**

    ```bash
    pip install -r requirements.txt
    ```

3.  **Install Node.js dependencies:**

    ```bash
    npm install
    ```

4.  **Apply database migrations:**

    ```bash
    python manage.py migrate
    ```

## Development

To run the project locally, you need two terminal sessions.

### 1. Tailwind CSS Watcher

Start the Tailwind CLI to watch for changes in your templates and rebuild the CSS file:

```bash
npm run dev
```

### 2. Django Development Server

Start the Django server:

```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000/` to see the application.

## Building for Production

To build the minified CSS for production:

```bash
npm run build
```

## Code Formatting

This project uses Prettier with the Tailwind CSS plugin.

To format your code:

```bash
npx prettier --write .
```

## Design

https://www.figma.com/design/Bbdf30nPL1sT6y9FXt86vE/Free-Pet-Grooming-Figma-Template-%E2%80%93-WhiskerWash-9-Page-Website-Kit-for-Groomers--Community-?node-id=2029-2087&t=gVEEwgNalekMTK2P-0
