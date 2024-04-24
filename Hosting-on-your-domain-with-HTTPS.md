# How to Host Blogo on Your Domain Using Caddy and Docker

This guide will show you how to use **Caddy** as a web server to host **Blogo** on a domain of your choice with automatic HTTPS. Before you begin, make sure you have the following:

- Docker installed on your server: https://docs.docker.com/engine/install/
- A registered domain name and access to its DNS settings
- A server with SSH access

> [!NOTE] 
> Since blogo is very lightweight, you can run it on a very cheap server.

## Step 1: Configure Your Domain
First, point your domain to the IP address of your server. This is necessary for generating an SSL certificate automatically via Caddy.

| Type | Host       | Value         |
|------|------------|---------------|
| A    | (SUB)DOMAIN | IP_ADDRESS   |

This is an example DNS record. The host value should be set to either the root domain or a sub-domain. The value should be the IP address of your server.

## Step 2: Prepare the Environment
Create a directory on your server to store Blogo's files. Then, navigate into this directory and download the `.env` configuration file:
```bash
wget https://raw.githubusercontent.com/pluja/blogo/main/example.env -O .env
```

Edit the `.env` file and update the `BLOGO_URL` to your domain, starting with `https://`. Edit any other variables to your liking.

## Step 3: Set Up Docker Compose
Create a `docker-compose.yml` file in the same directory with the following content:

```yaml
services:
  caddy:
    image: lucaslorentz/caddy-docker-proxy:latest
    container_name: caddy
    ports:
      - "80:80"
      - "443:443"
    networks:
      - caddy
    restart: unless-stopped
    volumes:
      - caddy_data:/data
      - /var/run/docker.sock:/var/run/docker.sock:ro
    
  blogo:
    image: pluja/blogo:latest
    container_name: blogo
    networks:
      - caddy
    restart: unless-stopped
    env_file: .env
    volumes:
      - ./articles:/app/articles
    labels:
      caddy: REPLACE_WITH_YOUR_DOMAIN
      caddy.reverse_proxy: "{{upstreams 3000}}"

networks:
  caddy:
    name: caddy

volumes:
  caddy_data:
```

Replace `REPLACE_WITH_YOUR_DOMAIN` with the domain you have configured. This time, do not set the `http` or `https` prefix. Example value: `blogo.example.com`

## Step 4: Launch the Services
Ensure that your domain's DNS settings have propagated by checking a site like [DNS Checker](https://dnschecker.org/#A/your_domain.com).

Run the following command to start up your services:
```bash
docker compose up -d
```

## Step 5: Access Your Blog
Allow a few minutes for the SSL certificate to be created by Caddy. Then, you can access your Blogo instance at your domain.

You’ve now successfully hosted Blogo on your own domain using Docker and Caddy!
