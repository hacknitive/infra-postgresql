<p align="center">
  <img src="https://wiki.postgresql.org/images/a/a4/PostgreSQL_logo.3colors.svg" alt="PostgreSQL Logo" width="200">
</p>

# Ready-to-Use PostgreSQL Docker Infrastructure

This repository provides a containerized, production-ready solution for deploying a PostgreSQL server using Docker and Docker Compose. It is designed for easy configuration, persistent data storage, automated database initialization, and straightforward management, making it simple to get a robust PostgreSQL instance running in minutes.

## Table of Contents

- [Ready-to-Use PostgreSQL Docker Infrastructure](#ready-to-use-postgresql-docker-infrastructure)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
  - [Features](#features)
  - [Prerequisites](#prerequisites)
  - [Setup \& Configuration](#setup--configuration)
      - [1. Clone the Repository](#1-clone-the-repository)
      - [2. Create Local Configuration Files](#2-create-local-configuration-files)
      - [3. Prepare Initialization Scripts (Optional but Recommended)](#3-prepare-initialization-scripts-optional-but-recommended)
      - [4. Review and Customize Configuration](#4-review-and-customize-configuration)
  - [Running PostgreSQL](#running-postgresql)
  - [Connecting to PostgreSQL](#connecting-to-postgresql)
  - [Key Concepts Explained](#key-concepts-explained)
    - [Automated Initialization](#automated-initialization)
    - [Data Persistence](#data-persistence)
    - [Custom Configuration](#custom-configuration)
    - [Logging](#logging)
  - [Project Structure](#project-structure)
  - [License](#license)
  - [Conclusion](#conclusion)

## Overview

This solution uses:
- **PostgreSQL** — a powerful, open-source object-relational database system.
- **Docker Compose** — to manage and orchestrate the PostgreSQL container deployment easily.
- **`.env` and `postgresql.conf`** — for clean and separate configuration of the Docker environment and the PostgreSQL instance itself.
- **Initialization Scripts** — to automatically create users, databases, and extensions on the first run.

The setup is designed to be highly configurable, secure, and portable, following best practices for containerized database services.

## Features

- ✅ **Persistent Storage:** Data is stored on the host machine in `./pg_data`, surviving container restarts and removals.
- ✅ **Custom Configuration:** Easily tune the live PostgreSQL server by editing the `postgresql.conf` file.
- ✅ **Automated Setup:** Place `.sql` and `.sh` scripts in `./init-scripts` to automatically prepare your database on its first launch.
- ✅ **Environment-Based Settings:** All container settings, ports, and passwords are managed in a single `.env` file.
- ✅ **Built-in Health Checks:** The container's health is monitored to ensure it's ready to accept connections before other services try to connect.
- ✅ **Robust Volume Mounting:** Uses the officially recommended subdirectory mount strategy to prevent common `initdb` errors.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/) installed on your host machine.
- Basic command-line/terminal knowledge.

## Setup & Configuration

To get started, create your local configuration files from the provided examples. This ensures that your custom settings and secrets are never committed to version control.

#### 1. Clone the Repository
```bash
git clone https://github.com/your-username/infra-postgres.git
cd infra-postgres
```

#### 2. Create Local Configuration Files
Copy all `.example` files to create your local, active configuration files.

```bash
# Create the environment file for secrets and container settings
cp .env.example .env

# Create the Docker Compose file
cp docker-compose.yml.example docker-compose.yml

# Create the PostgreSQL configuration file
cp postgresql.conf.example postgresql.conf
```

#### 3. Prepare Initialization Scripts (Optional but Recommended)
To create a dedicated application user and database, copy the example init scripts.

```bash
# Copy the SQL script to create a user and database
cp init-scripts/01-create-app-database.sql.example init-scripts/01-create-app-database.sql

# Copy the shell script to enable extensions
cp init-scripts/02-enable-extensions.sh.example init-scripts/02-enable-extensions.sh

# IMPORTANT: Make the shell script executable
chmod +x init-scripts/02-enable-extensions.sh
```

#### 4. Review and Customize Configuration
- **`.env`**: **This is the most important file to edit.** Open it to set your `POSTGRES_PASSWORD`, superuser name, and default database.
- **`init-scripts/*.sql`**: If you copied the init scripts, edit them to change the application username, password, and database name to match your project's needs.
- **`postgresql.conf`**: Open this file to fine-tune your PostgreSQL instance (e.g., memory settings, logging).

## Running PostgreSQL

With the configuration files in place, launch the PostgreSQL container in detached mode:
```bash
docker compose up -d
```
This command will pull the PostgreSQL image if needed and start the container in the background.

- To check the status of your running container: `docker compose ps`
- To view its logs in real-time: `docker compose logs -f postgres`
- To stop the container: `docker compose down`
- To stop and remove all data: `docker compose down -v`

## Connecting to PostgreSQL

You can connect to your database using any standard PostgreSQL client (like `psql`, DBeaver, or DataGrip) with the following details, which are sourced from your `.env` file:

- **Host**: `localhost` (or your Docker host IP)
- **Port**: `POSTGRES_EXTERNAL_PORT` (default: 5432)
- **User**: `POSTGRES_USER` (for the superuser) or your custom user from the init script.
- **Password**: `POSTGRES_PASSWORD` or your custom password.
- **Database**: `POSTGRES_DB` or your custom database.

## Key Concepts Explained

### Automated Initialization
Any `.sh`, `.sql`, or `.sql.gz` files in the `./init-scripts` directory will be executed **alphabetically** when the container is created for the first time. This is the ideal way to:
- Create application-specific users and databases.
- Grant fine-grained permissions.
- Create schemas and enable extensions like `pgcrypto` or `uuid-ossp`.

### Data Persistence
This setup ensures your data is safe. The PostgreSQL data cluster is stored in the `./pg_data` directory on your host machine. This directory is mounted into the container, meaning all your data is retained even if you stop, destroy, or recreate the container.

### Custom Configuration
The `postgresql.conf` file is mounted directly into the container as a read-only file. Any changes you make to this file on your host will be applied after a container restart (`docker compose restart postgres`). This allows you to tune performance, logging, and security settings without rebuilding the Docker image.

### Logging
By default, PostgreSQL logs are directed to `stderr`, which is the standard output for Docker containers. You can view all database logs directly using the `docker compose logs` command. The verbosity and format of these logs can be customized in `postgresql.conf`.

## Project Structure

The repository is structured to separate configuration templates from live, user-specific files, which are ignored by Git.
```
.
├── .gitignore                    # Ignores user-created files (.env, postgresql.conf, etc.)
├── LICENSE
├── README.md
├── .env.example                  # Template for environment variables (passwords, ports)
├── docker-compose.yml.example    # Template for Docker Compose service definition
├── postgresql.conf.example       # Template for detailed PostgreSQL server settings
├── init-scripts/                 # Directory for automated initialization scripts
│   ├── .gitignore
│   ├── 01-create-app-database.sql.example
│   └── 02-enable-extensions.sh.example
└── pg_data/                      # Host directory for persistent PostgreSQL data (created on run)
    └── .gitignore
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Conclusion

This project provides a simple, secure, and standardized way to deploy PostgreSQL for development and production environments. By separating configuration from the container definition and leveraging powerful initialization features, you can quickly set up a persistent and configurable PostgreSQL instance for any application.