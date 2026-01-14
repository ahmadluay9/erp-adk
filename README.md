erp-adk/
├── erp_agent/
│   ├──__init__.py      
│   ├── agent.py
│   ├── config.py         
│   └── tools.py         
├── .env 
├── README.md            
├── .gitignore 
├── docker-compose.yml
├── notebook.ipynb
├── tools.yaml 
├── toolbox  
├── odoo_pg_pass  
└── requirements.txt

# docker-compose.yml
```yml
services:
  web:
    image: odoo:17.0
    depends_on:
      - db
    ports:
      - "8069:8069"
    volumes:
      - odoo-web-data:/var/lib/odoo
      # - ./config:/etc/odoo
      - ./addons:/mnt/extra-addons
    environment:
      - PASSWORD_FILE=/run/secrets/postgresql_password
    secrets:
      - postgresql_password

  db:
    image: postgres:15
    environment:
      - POSTGRES_DB=postgres
      - POSTGRES_PASSWORD_FILE=/run/secrets/postgresql_password
      - POSTGRES_USER=odoo
      - PGDATA=/var/lib/postgresql/data/pgdata
    volumes:
      - odoo-db-data:/var/lib/postgresql/data/pgdata
    secrets:
      - postgresql_password
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U odoo -d postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

  toolbox:
    image: us-central1-docker.pkg.dev/database-toolbox/toolbox/toolbox:0.24.0
    hostname: toolbox
    platform: linux/amd64
    ports:
      - "5000:5000"
    volumes:
      # Mount the specific tools.yaml file from your root to the config path
      - ./tools.yaml:/config/tools.yaml
    command: [ "toolbox", "--tools-file", "/config/tools.yaml", "--address", "0.0.0.0","--ui"]
    depends_on:
      web:
        condition: service_started

volumes:
  odoo-web-data:
  odoo-db-data:

secrets:
  postgresql_password:
    file: odoo_pg_pass
```

# tools.yaml
```yml
sources:
  odoo-source:
    kind: http
    baseUrl: http://web:8069

tools:
  odoo-auth:
    kind: http
    source: odoo-source
    method: POST
    path: /jsonrpc
    description: Authenticate with Odoo to retrieve the User ID (UID).
    headers:
      Content-Type: application/json
    bodyParams:
      - name: database
        description: The name of the Odoo database
        type: string
      - name: username
        description: The login email or username
        type: string
      - name: password
        description: The user password or API key
        type: string
    requestBody: |
      {
        "jsonrpc": "2.0",
        "method": "call",
        "params": {
          "service": "common",
          "method": "authenticate",
          "args": [
            "{{.database}}",
            "{{.username}}",
            "{{.password}}",
            {}
          ]
        },
        "id": 1
      }

  odoo-search:
    kind: http
    source: odoo-source
    method: POST
    path: /jsonrpc
    description: Search for records in Odoo and read specific fields.
    headers:
      Content-Type: application/json
    bodyParams:
      - name: database
        description: The Odoo database name
        type: string
      - name: uid
        description: The User ID (integer) obtained from the auth tool
        type: integer
      - name: password
        description: The user password or API key
        type: string
      - name: model
        description: The technical name of the model (e.g., res.partner)
        type: string
      - name: domain
        description: The search domain as a JSON string (e.g. "[['is_company', '=', true]]")
        type: string
      - name: fields
        description: List of fields to retrieve
        type: array
        items:
          name: field_name
          description: The name of the field
          type: string
      - name: limit
        description: Maximum number of records to return
        type: integer
    requestBody: |
      {
        "jsonrpc": "2.0",
        "method": "call",
        "params": {
          "service": "object",
          "method": "execute_kw",
          "args": [
            "{{.database}}",
            {{.uid}},
            "{{.password}}",
            "{{.model}}",
            "search_read",
            {{.domain}},
            {
              "fields": {{json .fields}},
              "limit": {{.limit}}
            }
          ]
        },
        "id": 2
      }
```