```mermaid 
flowchart LR
    start(("cron scheduled 
        time reached"))
    validateconfig(("Check config
        validity"))
    configvalid{"Config
        is valid"}
    photojob(("Run Photo
        Importer Job"))
    thumbjob(("Run
        Thumbnail
        Job"))
    exifjob(("Fill in
        Exif Data"))
    endjob((Close App))

    start --> validateconfig
    validateconfig --> configvalid
    configvalid --> |yes|photojob
    photojob --> thumbjob
    thumbjob --> exifjob
    exifjob --> endjob
    configvalid --> |no|endjob
```

```mermaid 
flowchart LR
    start(("Check config
        validity"))
    consoleapp["Console app launched
        with path to config JSON"]
    configprovided{"Config path 
        provided"}
    configpresent{"Config file
        is present"}
    programhelp["Write program help
        text to console"]
    writenoconfig["Write error
        to console"]
    readconfig[Read config]
    configvalid{"Config file
        is valid"}
    continue(("Continue
        process"))
    endjob((Close App))


    start --> consoleapp
    consoleapp --> configprovided  
    configprovided -->|yes| configpresent  
    configprovided -->|no| programhelp 
    configpresent -->|yes| readconfig
    readconfig --> configvalid
    configvalid --> |yes| continue
    configvalid --> |no| writenoconfig
    configpresent -->|no| writenoconfig
    writenoconfig --> endjob
    programhelp --> endjob 
```

```mermaid 
flowchart LR
    startjob(("Run Photo
        Importer Job"))
    direxists{"Drop
        Directory
        Exists"}
    nodirmsg["Write error to console"]
    pullanotherjob[("Check if another
        job is running
        on this DB")]
    anotherjobrun{"No other job
        is running"}
    claimexclusive[("Claim exclusitivity
        on this DB")]
    findfiles["Find all files in
        the Drop Directory"]
    islastfile{"Any files
        left?"}
    processfile(("Process
        File"))
    releaseexclusive[("Release exclusitivity
        on this DB")]
    endjob(("Return"))

    startjob --> direxists
    direxists -->|yes| pullanotherjob
    pullanotherjob --> anotherjobrun
    anotherjobrun -->|no| nodirmsg
    direxists -->|no| nodirmsg
    anotherjobrun -->|yes| claimexclusive
    claimexclusive --> findfiles
    findfiles --> islastfile
    islastfile -->|no| releaseexclusive
    islastfile -->|yes| processfile
    processfile --> islastfile
    releaseexclusive --> endjob
    nodirmsg --> endjob
```