```mermaid 
flowchart LR
    cronstart(("cron scheduled 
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
    cronend((Close App))

    cronstart --> validateconfig
    validateconfig --> configvalid
    configvalid --> |yes|photojob
    photojob --> thumbjob
    thumbjob --> exifjob
    exifjob --> cronend
    configvalid --> |no|cronend
```

```mermaid 
flowchart LR
    configstart(("Check config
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
    configfilevalid{"Config file
        is valid"}
    continue(("Continue
        process"))
    configend((Close App))

    configstart --> consoleapp
    consoleapp --> configprovided  
    configprovided -->|yes| configpresent  
    configprovided -->|no| programhelp 
    configpresent -->|yes| readconfig
    readconfig --> configfilevalid
    configfilevalid --> |yes| continue
    configfilevalid --> |no| writenoconfig
    configpresent -->|no| writenoconfig
    writenoconfig --> configend
    programhelp --> configend 
```

```mermaid 
flowchart LR
    startimportjob(("Run Photo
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
    endimportjob(("Return"))

    startimportjob --> direxists
    direxists -->|yes| pullanotherjob
    anotherjobrun -->|no| nodirmsg
    pullanotherjob --> anotherjobrun
    direxists -->|no| nodirmsg
    anotherjobrun -->|yes| claimexclusive
    claimexclusive --> findfiles
    findfiles --> islastfile
    islastfile -->|yes| processfile
    islastfile -->|no| releaseexclusive
    processfile --> islastfile
    releaseexclusive --> endimportjob
    nodirmsg --> endimportjob
```

```mermaid 
flowchart LR
    startprocessFile(("Process
        File"))
    readfilehash["Calculate
        MD5 Hash"]
    searchfilehash[("Look for existing 
        file with same hash")]
    hashmatch{"Matching
        file found"}
    filefound["Log existence
        to console"]
    stashfile[("Store file, hash, &
        creation date in DB")]
    copyfile["Copy file to
        storage directory"]
    verifyfile(("Verify file
        was stored"))
    verified{"Verification
        passed"}
    deleteoriginal["Delete file
        from drop folder"]
    endprocessfile(("Return"))

    startprocessFile --> readfilehash
    readfilehash --> searchfilehash
    searchfilehash --> hashmatch
    hashmatch -->|yes| filefound
    filefound --> endprocessfile
    hashmatch -->|no| stashfile
    stashfile --> copyfile
    copyfile --> verifyfile
    verifyfile --> verified
    verified -->|yes| deleteoriginal
    deleteoriginal --> endprocessfile
    verified -->|no| endprocessfile
```