# Overview

This project installs the service n8n locally using Docker.

# Requirements

You need Docker Desktop installed and running in your computer.

# Procedure

Clone this repository:

```bash
git clone
```

Open the terminal and navigate into the directory created:

```bash
cd n8n
```

Copy the file `.env.template` as `.env`:

```bash
cp .env.template .env
```

Edit the .env file with your required parameters.

Run:

```bash
docker compose up -d
```

Once the service has started, open a web browser and navigate to http://localhost:5678 (or your custom host and port if you've changed them).