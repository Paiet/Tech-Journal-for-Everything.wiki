## Security data analytics

-   Data aggregation and correlation
    -   Rounding up logs in a centralized area
    -   Separates the logs into their respective categories
    -   Each system can act as a supplement to the other systems
        -   More intensely monitored systems may catch things that lesser monitored systems don't
        -   Lesser monitored systems may be targeted in a way more heavily monitored systems aren't; potentially catching esoteric attacks
-   Trend analysis
    -   Looks at the overall state of the systems and tries to predict unexpected changes
        -   Also can give you an idea of where the state of security may go
        -   EXAMPLE
            -   Predict that XSS vulns are on the rise
            -   React by implementing stronger XSS safeguards
-   Historical analysis
    -   Used as data for Trend analysis
    -   Could reveal where you're most likely to be attacked in the future

- Manual review

-   Firewall log
-   Syslogs
-   Authentication logs
-   Event logs
    -   Logon success Event ID 4624
    -   Logon Failure Event ID 4625