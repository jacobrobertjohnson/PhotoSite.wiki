```mermaid 
flowchart LR
    lenovo("Lenovo Mini PC
        w/ Ubuntu Server")
    storage[("External 2TB
        Storage Drive")]
    backup1[("External 4TB
        Backup Drive
        (Onsite)")]
    backup2[("External 4TB
        Backup Drive
        (Offsite)")]
    cloudflare(("Cloudflare
        Proxy"))
    mobile1["My
        Phone"]
    mobile2["Wife's
        Phone"]
    laptop["My
        Laptop"]

    style cloudflare fill:#f39c6b,color:black,stroke:black;
    style lenovo fill:black,color:white,stroke:white;
    
    classDef storage fill:#2c5530,color:white,stroke:white;
    class storage,backup1,backup2 storage

    classDef device fill:#65def1,color:black,stroke:black;
    class mobile1,mobile2,laptop device

    lenovo -->|Argo Tunnel| cloudflare

    backup2 -.->|Rotates Monthly| backup1
    backup1 -.->|Rotates Monthly| backup2

    subgraph Internal Network
        storage <-->|USB| lenovo
        lenovo -->|USB| backup1
    end

    cloudflare -->|External Internet| mobile1
    cloudflare -->|External Internet| mobile2
    cloudflare -->|External Internet| laptop
```