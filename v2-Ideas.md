* Special types for int constants
* Client struct stores PAM session password in memory, across connections if no file is specified (No need to reauth with PAM if no file is specified)
* Single DataObj reference and replicas are stored within (rather than duplicates)