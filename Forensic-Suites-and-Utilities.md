Forensic Suites and Utilities
-----------------------------

- Forensic investigation suite

-   Analysis utilities
    -   Forensic Suites
        -   FTK
        -   EnCase
        -   Magnet
        -   Autopsy/SleuthKit
    -   Forensic OS
        -   CAINE
        -   SIFT
    -   Imaging utilities
        -   Rhino Hunt files
            -   https://www.cfreds.nist.gov/dfrws/Rhino_Hunt.html
        -   dd (Data Destroyer LOL)
            -   Image Partition
                -   `dd if=/dev/sda1 of=/dev/sdb1 bs=64K conv=noerror,sync status=progress`
            -   Full disk image
                -   `dd if=/dev/sdX of=/dev/sdY bs=64K conv=noerror,sync status=progress`
        -   FTK Imager Lite
            -   Runs in Windows
Forensic Suites and Utilities Pt.2
----------------------------------

-   Data carving
    -   The discovery of hidden data in the "slack space" of a filesystem
        -   Data can be purposely hidden
        -   Could be data remnants
    -   Foremost
        -   `foremost -t doc,jpg,pdf,xls -i /root/RHINO/RHINOUSB.dd`
    -   Bulk Extractor
        -   `bulk_extractor -S jpeg_carve_mode=2 RHINO/RHINOUSB.dd -o /root/RHINO`
-   Alternate Data Streams(ADS)
    -   "Hidden" data in NTFS
    -   `C:\> notepad.exe test.txt:hidden.txt`
        -   Notepad will open `hidden.txt` first
            -   Save secret data
            -   Close notepad
        -   Use notepad to save data to `test.txt`
        -   Perform `dir`
            -   Notice you don't see `hidden.txt`
        -   Perform `dir /R`
Forensic Suites and Utilities Pt.3
----------------------------------

-   Memory dumps
    -   Allows you to see what was in volatile memory before you shut down victim machine and lose it
        -   Encryption keys
        -   Malware discovery
    -   How to dump memory
        -   Linux
            -   `memdump`
            -   `dd if=/dev/(f)mem of=/tmp/dump.dd`
        -   Windows
            -   FTK
            -   Autopsy
    -   Volatility
        -   man file

-   Chain of custody
    -   Maintaining the integrity of the gathered evidence
    -   Chain of custody forms
    -   Barcodes
-   Hashing utilities
    -   md5sum
    -   shasum