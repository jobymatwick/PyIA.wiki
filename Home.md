Welcome to the PyIA wiki!

Use the sidebar to the right to navigate the wiki.

## PyIA Flowchart
The diagram below shows a high-level flowchart of the applications operation.

```mermaid
graph TD
    START([Start]) --> A[Attempt = 0]
    --> C([ ]) --> R{{Attempt++ < max retries?}}
    R -->|Yes| B[/Read Wireguard Status/]
    B --> CONN{{Connected to server?}}
    CONN -->|Yes| IP[/Read public IP/]
    --> WORK{{Connection working?}}
    WORK -->|Yes| PF[/Update port forwarding/]
    --> PORT{{Same port?}}
    PORT -->|Yes| END
    PORT -->|No| CMD[Run port change command] --> END
    WORK --> |No| DEL[Stop connection] --> C
    CONN -->|No| REG[Download region list]
    --> KEY[Generate Wireguard keypair]
    --> AUTH[Authenticate with server]
    --> CRE[Start connection] --> C
    R -->|No| END([End])
```
