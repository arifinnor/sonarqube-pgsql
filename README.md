# SonarQube with PostgreSQL Docker Compose Setup

This Docker Compose configuration sets up SonarQube with PostgreSQL database.

## Prerequisites

- Docker
- Docker Compose

## Quick Start

1. **Start the services:**
   ```bash
   docker-compose up -d
   ```

2. **Wait for services to be ready:**
   - PostgreSQL will be available on port 5432
   - SonarQube will be available on port 9000

3. **Access SonarQube:**
   - Open your browser and go to: http://localhost:9000
   - Default credentials: `admin` / `admin`

## Services

### PostgreSQL
- **Image:** postgres:15
- **Port:** 5432
- **Database:** sonarqube
- **Username:** sonarqube
- **Password:** sonarqube

### SonarQube
- **Image:** sonarqube:latest
- **Port:** 9000
- **Depends on:** PostgreSQL

## Volumes

The following volumes are created to persist data:
- `postgres_data`: PostgreSQL database files
- `sonarqube_data`: SonarQube data
- `sonarqube_extensions`: SonarQube extensions
- `sonarqube_logs`: SonarQube logs

## Useful Commands

```bash
# Start services in background
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down

# Stop services and remove volumes (WARNING: This will delete all data)
docker-compose down -v

# Restart a specific service
docker-compose restart sonarqube
```

## Security Notes

⚠️ **Important:** This is a development setup. For production use:
- Change default passwords
- Use environment variables for sensitive data
- Configure proper SSL/TLS
- Set up proper backup strategies
- Consider using secrets management

## Troubleshooting

1. **SonarQube not starting:** Check if PostgreSQL is healthy
2. **Port conflicts:** Ensure ports 9000 and 5432 are available
3. **Memory issues:** SonarQube requires at least 4GB RAM 