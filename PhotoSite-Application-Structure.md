```mermaid 
flowchart LR
    photosite(("Photo Website"))
    usersdata[("User Entitlement DB")]

    cron_fam1["Family1 Cron Schedule"]
    conf_fam1["Family1 Config File"]
    drop_fam1["Family1 Drop Directory"]
    impo_fam1[["Family1 Importer Job"]]
    stor_fam1["Family1 Storage Directory"]
    thum_fam1["Family1 Thumbnail Directory"]
    sqli_fam1[("Family1 Sqlite DB")]

    classDef cron fill:#052f5f,color:white,stroke:black;
    class cron_fam1 cron;

    classDef config fill:#218380,color:white,stroke:black;
    class conf_fam1 config;

    classDef folder fill:#f4f482,color:black,stroke:black;
    class drop_fam1,stor_fam1,thum_fam1,drop_fam2,stor_fam2,thum_fam2,drop_fam3,stor_fam3,thum_fam3 folder;

    classDef job fill:#5da271,color:white,stroke:black;
    class impo_fam1,impo_fam2,impo_fam3 job;

    classDef db fill:#454955,color:white,stroke:black;
    class sqli_fam1,sqli_fam2,sqli_fam3,usersdata db;

    classDef web fill:#c84630,color:white,stroke:black;
    class photosite web;

    subgraph Per-Family Importer & Storage Structure
        cron_fam1 --> conf_fam1
        conf_fam1 --> drop_fam1
        drop_fam1 <--> impo_fam1
        impo_fam1 <--> stor_fam1
        impo_fam1 <--> thum_fam1
        impo_fam1 <--> sqli_fam1
    end
    stor_fam1 --> photosite
    thum_fam1 <--> photosite
    sqli_fam1 --> photosite

    usersdata <--> photosite
```