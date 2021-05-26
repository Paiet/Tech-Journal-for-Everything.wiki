Identity and Access Management
------------------------------

- Security issues associated with context-based authentication

-   Time
    -   Attacks occur at night
    -   Windows
        -   `net user <username> /time:<day>,<time>`
        -   `net user dlowrie /time:M-F,8am-6pm`
-   Location
    -   Attacks can come from anywhere
-   Frequency
    -   Attacks can happen like a machine gun
        -   Brute-force login
        -   DDoS
-   Behavioral
    -   Behaviors must be learned FIRST
    -   Unknown behaviors are allowed

- Security issues associated with identities

-   Personnel
    -   Insider threat
    -   Social Engineering
        -   Phishing/Spear-Phishing
    -   Security Awareness Training
-   Endpoints
    -   Capture Attacks
        -   Keystroke logger
        -   Screen Capture
    -   Cred Stealing
-   Servers
-   Services
-   Roles
-   Applications

- Security issues associated with identity repositories

-   Directory services
    -   LDAP is common
        -   Like a phonebook for digital identities
        -   Contact info
        -   Org hierarchy
    -   DoS/DDoS
        -   Use Replication to mitigate
    -   Allows anonymous and unauthenticated access
        -   Disallow
        -   Enable authenticated access only
            -   Require password auth
            -   Require the use of TLS
    -   LDAP Injection Attack
        -   Passing LDAP queries through unnatural means
            -   Unnatural = Web app that support LDAP queries
    -   Pass the Hash
        -   Passwords can be secured by hashing/salting
            -   CRYPT,MD5,SHA,SASL,SSHA
        -   One doesn't actually have to crack the password to authenticate
            -   You just need the hash string
    -   ACLs
        -   Directory object ACCESS can be limited
        -   MODIFICATION of directory objects can be limited