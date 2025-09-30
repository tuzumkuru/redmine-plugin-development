# Redmine Plugin Development Environment

This repository provides a Docker-based development environment for creating Redmine plugins.

## Prerequisites

- Docker
- Docker Compose

## Getting Started

1. **Clone this repository:**
   ```bash
   git clone <this-repo-url> my-plugin-project
   cd my-plugin-project
   ```

2. **Navigate to the `plugins` directory:**
   ```bash
   cd plugins
   ```

3. **Clone your plugin's repository:**
   ```bash
   git clone <your-plugin-repo-url>
   ```

4. **Start the Redmine environment:**
   ```bash
   cd ..
   docker compose up -d
   ```

5. **Access Redmine:**
   - Redmine will be available at [http://localhost:3000](http://localhost:3000).
   - The default admin credentials are `admin` / `admin`.

6. **Mailhog:**
   - A Mailhog instance is included for testing email functionality.
   - The Mailhog web UI is at [http://localhost:8025](http://localhost:8025).
