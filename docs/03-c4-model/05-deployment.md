# C4 Deployment: where the containers run

The repository deploys nothing. This diagram shows how the parts run on a developer machine. There is no production environment in the repository, so none is drawn.

```mermaid
flowchart TB
    subgraph devMachine ["Developer machine [Deployment node: macOS or Linux workstation]"]
        goProgs["<b>Go programs</b><br/>[Container: Go binaries run with go run]<br/>Connection Demo, Redis Demo, SQL CRUD Exercises, Transaction Module tests"]
        makeTool["<b>Makefile targets</b><br/>[Container: make]<br/>Start, migrate, generate and test"]
    end
    subgraph dockerNode ["Docker Compose [Deployment node: local containers]"]
        dbI[("<b>PostgreSQL</b><br/>[Container: PostgreSQL 15 or latest]<br/>Exercise databases, port 5432")]
    end
    subgraph redisNode ["Redis [Deployment node: not defined in repository]"]
        redisI["<b>Redis Server</b><br/>[External System]<br/>localhost port 6379, no password set in code"]
    end

    goProgs -->|"Connects with a connection string in source<br/>[SQL/TCP, lib/pq]"| dbI
    makeTool -->|"Starts and stops the container<br/>[docker compose]"| dbI
    makeTool -->|"Applies migrations with DB_URL<br/>[migrate]"| dbI
    goProgs -->|"Sets, gets and deletes keys<br/>[RESP/TCP, port 6379]"| redisI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class goProgs,makeTool,dbI c4container
    class redisI c4external
    style devMachine fill:none,stroke:#444444
    style dockerNode fill:none,stroke:#444444
    style redisNode fill:none,stroke:#444444
```

The repository does not start Redis. The learner must run a Redis server on `localhost:6379` before the Redis Demo runs. The Redis node is shown as "not defined in repository" for that reason.

**Evidence:** `2) Backend/Database Connection D&P/docker-compose.yml`, `2) Backend/Go_Transaction/docker-compose.yml`, `2) Backend/Generate CRUD Golang Code From SQL/1) SQL/docker-compose.yml`, `2) Backend/Go_Transaction/Makefile`, `2) Backend/Redis/redis_go_test/main.go`
