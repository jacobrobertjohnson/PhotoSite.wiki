```mermaid 
flowchart LR
    photosite(("Photo Website"))
    usersdata[("User Entitlement DB")]

    drop_fam1["Family1 Drop Directory"]
    impo_fam1[["Family1 Importer Job"]]
    stor_fam1["Family1 Storage Directory"]
    sqli_fam1[("Family1 Sqlite DB")]

    drop_fam2["Family2 Drop Directory"]
    impo_fam2[["Family2 Importer Job"]]
    stor_fam2["Family2 Storage Directory"]
    sqli_fam2[("Family2 Sqlite DB")]

    drop_fam3["Family3 Drop Directory"]
    impo_fam3[["Family3 Importer Job"]]
    stor_fam3["Family3 Storage Directory"]
    sqli_fam3[("Family3 Sqlite DB")]

    classDef folder fill:#f4f482,color:black,stroke:black;
    class drop_fam1,stor_fam1,drop_fam2,stor_fam2,drop_fam3,stor_fam3 folder;

    classDef job fill:#5da271,color:white,stroke:black;
    class impo_fam1,impo_fam2,impo_fam3 job;

    classDef db fill:#454955,color:white,stroke:black;
    class sqli_fam1,sqli_fam2,sqli_fam3,usersdata db;

    classDef web fill:#c84630,color:white,stroke:black;
    class photosite web;

    subgraph Family 1
        drop_fam1 --> impo_fam1
        impo_fam1 --> stor_fam1
        impo_fam1 --> sqli_fam1
    end
    stor_fam1 --> photosite
    sqli_fam1 --> photosite

    subgraph Family 2
        drop_fam2 --> impo_fam2
        impo_fam2 --> stor_fam2
        impo_fam2 --> sqli_fam2
    end
    stor_fam2 --> photosite
    sqli_fam2 --> photosite

    subgraph Family 3
        drop_fam3 --> impo_fam3
        impo_fam3 --> stor_fam3
        impo_fam3 --> sqli_fam3
    end

    stor_fam3 --> photosite
    sqli_fam3 --> photosite

    usersdata <--> photosite
```