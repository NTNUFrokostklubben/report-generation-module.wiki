Welcome to the report-generation-module wiki!

The report generation service is responsible for writing classified and unclassified image analysis results to PDF.
This service has no command line interface and must be ran using the gRPC server system. This means the service is only usable with the actual protobuf RPCs. To use the service you can either use the [SKAVL](https://github.com/NTNUFrokostklubben/SKAVL) frontend, or use the spoofed clients in this [repo](https://github.com/NTNUFrokostklubben/report-generation-module/tree/main/tests/manual_tests)