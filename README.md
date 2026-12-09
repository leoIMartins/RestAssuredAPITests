# REST Assured API Test Examples

Java examples for API testing with REST Assured and JUnit, organized as two independent Maven projects:

- `BarrigaRest` contains API scenarios for authentication, accounts, transactions, and balances.
- `CursoRest` contains examples for HTTP methods, request data, JSON, XML, and schema validation.

## Requirements

- Java
- Maven
- The corresponding API services and test data configured for each project

Each project has its own `pom.xml`; run Maven from that project's directory. The examples are organized under `src/main/java`, so the default Maven test phase may not discover them as tests without additional configuration.
