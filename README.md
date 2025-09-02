# n8n Docker Environment

This repository contains a Docker environment to run n8n locally with PostgreSQL and Redis.

## Prerequisites

- Docker
- Docker Compose

## Quick Start

1. **Clone or download this repository**
   ```bash
   git clone <repository-url>
   cd n8n-docker
   ```

2. **Start the services**
   ```bash
   docker-compose up -d
   ```

3. **Access n8n**
   - Open your browser and go to: `http://localhost:5678`
   - Login credentials:
     - Username: `admin`
     - Password: `password`

## Services

The Docker Compose setup includes:

- **n8n**: The main n8n application
- **PostgreSQL**: Database for storing workflows and data
- **Redis**: Caching and queue management

## Configuration

### Environment Variables

Copy the example environment file and modify as needed:

```bash
cp env.example .env
```

Key configuration options:

- `N8N_BASIC_AUTH_USER` / `N8N_BASIC_AUTH_PASSWORD`: Authentication credentials
- `N8N_HOST`: Hostname for n8n (default: localhost)
- `N8N_PORT`: Port for n8n (default: 5678)
- `N8N_DATABASE_POSTGRESDB_PASSWORD`: Database password

### Volumes

Data is persisted in Docker volumes:
- `n8n_data`: n8n application data
- `postgres_data`: PostgreSQL database data
- `redis_data`: Redis cache data

## Management Commands

### Start services
```bash
docker-compose up -d
```

### Stop services
```bash
docker-compose down
```

### View logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f n8n
```

### Restart services
```bash
docker-compose restart
```

### Remove everything (including data)
```bash
docker-compose down -v
```

## Security Notes

⚠️ **Important**: This setup is for local development only. For production:

1. Change default passwords
2. Use environment variables for sensitive data
3. Configure proper SSL/TLS
4. Set up proper authentication
5. Use secrets management

## Troubleshooting

### Port already in use
If port 5678 is already in use, change the port mapping in `docker-compose.yml`:
```yaml
ports:
  - "5679:5678"  # Use port 5679 instead
```

### Database connection issues
Ensure PostgreSQL is fully started before n8n:
```bash
docker-compose up postgres -d
# Wait a few seconds
docker-compose up n8n -d
```

### Reset data
To completely reset all data:
```bash
docker-compose down -v
docker-compose up -d
```

## Customization

### Custom n8n version
Edit the `docker-compose.yml` file and change the image tag:
```yaml
image: n8nio/n8n:0.234.0  # Specific version
```

### Additional environment variables
Add more environment variables to the n8n service in `docker-compose.yml` as needed.

## Support

For more information about n8n configuration options, visit:
- [n8n Documentation](https://docs.n8n.io/)
- [n8n Docker Hub](https://hub.docker.com/r/n8nio/n8n)
