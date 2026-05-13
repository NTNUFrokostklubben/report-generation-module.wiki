
Arguments can be checked by running.
```shell
python .\src\server.py --help
```

The application can only run as a gRPC server that waits for client connections to invoke services.
To launch the application  via the command line, use the following syntax.
```shell
python .\src\server.py
```

When running the service through the command line, no arguments are required; optional arguments can be passed.

Change [port number] to your port number

```shell
python .\src\server.py -p [port number]
python .\src\server.py --port [port number]
```

Determines if all or only local connections should be accepted. If this argument is present, the server's IP will be 127.0.0.1; if this argument is omitted, the IP will be set to 0.0.0.0, meaning it will accept all connections

```shell
python .\src\server.py -l
python .\src\server.py --local
```
Use `--help` or `-h` for more information about optional arguments