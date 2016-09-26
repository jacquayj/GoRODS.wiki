* Special types for int constants: https://splice.com/blog/iota-elegant-constants-golang/
* Client struct stores PAM session password in memory, across connections if no file is specified (No need to reauth with PAM if no file is specified)
* Single DataObj reference and replicas are stored within (rather than duplicates)
* MoveTo and CopyTo support ".." in target path
* RESTful HTTP Handler interface