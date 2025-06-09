## Project Overview & Quick Start
Rootara is an easy-to-deploy, consumer-grade genetic data hosting platform designed for self-hosting on users' own servers, ensuring data security. It supports importing personal genetic data from popular testing service providers like 23andMe and WeGene. By leveraging Docker Compose for quick installation and setup, users can securely perform various operations in their local environment, including ancestral analysis, genetic trait interpretation, and ClinVar database queries.

Rootara recommends using Docker Compose for deployment:

```yaml
version: '3.8'
services:
  backend:
    image: ghcr.io/pzweuj/rootara-backend:latest
    container_name: rootara-backend
    command: /bin/bash /app/init.sh
    volumes:
      - ./data:/data
    environment:
      - ROOTARA_API_KEY=rootara_api_key_default_001              # API key
    restart: unless-stopped
  frontend:
    image: ghcr.io/pzweuj/rootara:latest
    container_name: rootara-frontend
    ports:
      - "3000:3000"
    environment:
      - TZ=Asia/Shanghai                                         # Set timezone
      - ADMIN_EMAIL=admin@rootara.app                            # Set login account email
      - ADMIN_PASSWORD=rootara123                                # Set login password
      - JWT_SECRET=rootara_jwt_secret                            # JWT secret
      - ROOTARA_BACKEND_API_KEY=rootara_api_key_default_001      # Should be consistent with ROOTARA_API_KEY
      - ROOTARA_BACKEND_URL=http://backend:8000                  # Do not modify
      - NODE_ENV=production                                      # Do not modify
      - NEXT_TELEMETRY_DISABLED=1                                # Do not modify
    restart: unless-stopped
networks:
  default:
    name: rootara
```

## Ancestry Analysis
Rootara uses admix for ancestry analysis, which is based on the admixture algorithm.

## Trait Analysis
Rootara's trait analysis is user-customizable and includes two conditional functions: ```SCORE``` and ```IF```.

## ClinVar
Rootara filters the ClinVar database to provide annotation results such as pathogenic, likely pathogenic, uncertain significance, likely benign, and benign.