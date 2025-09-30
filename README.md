# Redmine Plugin Development Environment

This repository provides a Docker-based development environment for creating Redmine plugins.

## Prerequisites

- Docker
- Docker Compose (v2)

## Getting Started

1.  **Clone this repository:**
    ```bash
    git clone <this-repo-url> my-plugin-project
    cd my-plugin-project
    ```

2.  **Start the Redmine environment:**
    Before creating a plugin, the Redmine container must be running.
    ```bash
    docker compose up -d
    ```

3.  **Create a new plugin:**
    Use the following command to generate a new plugin skeleton. Replace `my_plugin` with the desired name for your plugin (e.g., `redmine_polls`).
    ```bash
    docker compose exec redmine bundle exec rails generate redmine_plugin my_plugin
    ```
    This will create a new directory `./plugins/my_plugin` with the basic plugin structure.

4.  **Develop your plugin:**
    Now you can start developing your plugin by editing the files in the `./plugins/my_plugin` directory.

5.  **Access Redmine:**
    - Redmine is available at [http://localhost:3000](http://localhost:3000).
    - The default admin credentials are `admin` / `admin`. You will be prompted to change this on your first login.

## Email Testing (Optional)

This environment includes an optional Mailhog service for testing email functionality. To enable it, use the `mail` profile when starting the services:

```bash
docker compose --profile mail up -d
```

The Mailhog web UI will be available at [http://localhost:8025](http://localhost:8_025).

## Directory Structure

-   `docker/`: Contains the configuration and setup files for the Docker environment.
-   `plugins/`: Your Redmine plugins go here. This directory is mounted into the Redmine container.

## Setup Scripts

The `docker/` directory contains scripts to help configure the environment. They are mounted at `/docker` inside the `redmine` container.

### Development Setup

To populate the development environment with initial data (users, projects, etc.), run the following command after starting the container:

```bash
docker compose exec redmine /docker/setup_redmine_dev.sh
```

### Test Setup

To prepare the environment for running plugin tests, you need to install the necessary gems and set up the test database. Run the following script:

```bash
docker compose exec redmine /docker/setup_redmine_tests.sh
```

## Running Plugin Tests

Once you have set up the test environment, you can run the tests for a specific plugin. For example, to run the tests for `my_plugin`:

```bash
docker compose exec redmine bundle exec rake redmine:plugins:test NAME=my_plugin
```
