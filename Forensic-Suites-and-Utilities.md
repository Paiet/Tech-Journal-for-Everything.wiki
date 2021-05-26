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