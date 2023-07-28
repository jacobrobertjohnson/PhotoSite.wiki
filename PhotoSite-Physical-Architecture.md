```mermaid 
flowchart LR
    lenovo["Lenovo Mini PC
        w/ Ubuntu Server"]
    storage["External 2TB
        Storage Drive"]
    backup1["External 4TB
        Backup Drive
        (Onsite)"]
    backup2["External 4TB
        Backup Drive
        (Offsite)"]
    cloudflare["Cloudflare
        Proxy"]
    mobile1["My
        Phone"]
    mobile2["Wife's
        Phone"]
    laptop["My
        Laptop"]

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