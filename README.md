# n8n automation stack

Example Docker Compose configuration for n8n, PostgreSQL, Evolution API, and an
Nginx reverse proxy.

## Before deploying

- Replace `example.com` in the Compose and Nginx configuration with your domain.
- Configure TLS certificate paths in `nginx.conf` for that domain.
- Copy `evolution.env.example` to `.env` and set strong, unique values for every
  variable. Keep `.env` private and never commit it.
- Review the exposed ports, proxy routes, and authentication settings for your
  environment before making services reachable.

The `.env.example` files contain variable names only; they are not production
credentials.
