Recap:

-   Link to show what we have done and what else to study: ** Manage a Server Core Server** https://docs.microsoft.com/en-us/windows-server/administration/server-core/server-core-administer
-   CMD/ netdom to remane/join to a domain
-   PowerShell to change IP and other settings such as join a domain with `Add-Computer`
-   Sconfig

Chart to show how to manage based on certian scenarios: https://docs.microsoft.com/en-us/windows-server/administration/manage-windows-server

-   NOTE: To manage remotely via PoweShell you must run: `Enable-PSRemoting`

Additional tools:

-   Netsh
-   MMCs
-   Remote Desktop Services
-   Remote Server Administration Tools for Windows 10 (RSAT) download: https://www.microsoft.com/en-us/download/details.aspx?id=45520
-   Only Professional or Enterprise with Desktop Expierence
-   RSAT for managing core
-   Server manager
    -   Manages on prem systems
    -   2008, 2012, and 2012R2 require some set prior:
    -   .Net Framework versions
    -   Windows Management Framework versions
    -   See link below: https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/hh831456(v=ws.11)

Configure WinRM WinRM overview https://technet.microsoft.com/en-us/library/dn265971(v=ws.11).aspx WinRM syntax examples https://blogs.technet.microsoft.com/askperf/2010/09/24/an-introduction-to-winrm-basics/ Windows Remote Management is the Microsoft implementation of the WS-Management Protocol. It uses SOAP (Simple Object Access Protocol) over HTTP and HTTPS, and thus is considered a firewall-friendly protocol. It was designed to provide interoperability and consistency for enterprise networks that have a variety of operating systems, to locate and exchange management information.

-   processes WimRM requests over the network using HTTP & HTTPS
-   Port HTTP 5985 or HTTPS 5986
-   We are Accessing WMI Windows Management Instumentation
-   DCOM- Older, proprietary, not Firewall friendly. RPC.
-   WinRM was designed to overcome these issues.
-   WinRM Works by default in a domain enviroment on server 2012 and later
-   Management Tools use processor resources, offload to client.
-   WS-Management or WS-Man Listener
-   Create Firewall exception
-   We will look at different ways to configure WinRM
-   Show in Services
-   Show in Server Manager

** winrm.exe quickconfig**

-   Open elevated CMD `winrm -?` Note the extra help displays what it does `cls` `winrm get winrm/config`
-   Note: Error Message same as PSremoting if not configured `winrm quickconfig` (winrm qc) `y` `y`
-   Note: Listener & firewall info
-   hostname
-   Switch to another PC
-   Launch PowerShell
-   See Below for WinRS
-   To list all the WinRM listeners, run this command: `Winrm en`