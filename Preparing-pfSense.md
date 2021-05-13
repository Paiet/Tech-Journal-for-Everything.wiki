* * * * *

-   Prepare pfSense

    -   Configure pfSense initially

    -   ```
           What do we minimally have to do prepare pfSense?

        ```

        -   Options from setup menu
            -   Configure LAN interface (1 and 2)
            -   Hardware vs. Virtual Interfaces (Be careful)
                -   https://portal.pfsense.org/docs/manuals/sg-4860-1u/io-ports.html
            -   Reset webConfigurator password
            -   Reset to factory defaults
            -   Reboot system
            -   Halt System
            -   Ping Host
            -   Shell
            -   pfTop
            -   Filter Logs
            -   Restart webConfigurator
            -   PHP shell + pfSense tools
            -   Update from Console
            -   Enable Secure Shell
            -   Restore Recent Configuration
            -   Restart PHP-FPM
                -   Restarts the daemon which handles PHP for nginx.
                -   run if GUI is running but cannot execute PHP scripts.
                -   run together with Restart webConfigurator
            -   Interfaces
        -   Starting the GUI
            -   Note the address
            -   Initial Wizard
            -   Initial Configuration from Scratch