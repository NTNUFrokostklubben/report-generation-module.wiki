# User guide

## Download 
Go to [[releases](https://github.com/NTNUFrokostklubben/report-generation-module/releases)](https://github.com/NTNUFrokostklubben/report-generation-module/blob/develop/src/server.py), open the assets dropdown for the latest version, and download for Windows (Linux might be implemented in the future).
The folder must be extracted before running.
## Running
The report generation service server can be started either as a executable through file explorer or through command line.
When starting as an executable, there service will use standard parameters.

To launch the server  through command line use while in the server folder or root folder:
```shell
.\skavl-report-server.exe
.\server\skavl-report-server.exe
```

### Server
When the server is started from the command line it is possible to add arguments for port and locality. 

Change [port number] to your port number
```shell
.\skavl-report-server.exe -p [port number]
.\skavl-report-server.exe --port [port number]
```

Determines if all or only local connections should be accepted. If this argument is present, the server's IP will be 127.0.0.1; if this argument is omitted, the IP will be set to 0.0.0.0, meaning it will accept all connections
```shell
.\skavl-report-server.exe -l
.\skavl-report-server.exe --local
```
Use `--help` or `-h` for more information about optional arguments