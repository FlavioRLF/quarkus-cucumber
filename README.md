# Testing a Quarkus customer API with Cucumber

What happens when a client asks for a customer who does not exist? This project expresses that contract in Portuguese Gherkin and checks the answer over HTTP: `GET /customer/999` must return `404`. The other scenarios cover creating, listing, retrieving, updating and deleting customers.

## Follow a scenario

1. The [feature file](src/test/resources/features/customer.feature) describes the request and its expected result. `Dado`, `Quando` and `Então` mean Given, When and Then.
2. Cucumber matches each line to a Java annotation in the [step definitions](src/test/java/com/dev/customer/CustomerStepsDefinitions.java). For the missing customer, the Given step tells the service mock to throw when asked for ID `999`.
3. The When step sends a real HTTP request with REST Assured. The [Quarkus resource](src/main/java/com/dev/customer/CustomerResource.java) receives the ID and turns the service exception into an HTTP response. The Then step checks the status the client actually received.

The [test producer](src/test/java/com/dev/customer/TestMockProducer.java) replaces `CustomerService` with a Mockito mock. Routing, status codes and JSON serialization are exercised; service logic, repository queries and PostgreSQL are not. For example, the list scenario reads the JSON response, matches both customers by ID and checks each customer's contact details without assuming a response order.

## Run the tests

With JDK 21, run the Maven wrapper from the repository root:

```powershell
.\mvnw.cmd test
```

On macOS or Linux, run `sh mvnw test`. The [test configuration](src/test/resources/application.properties) uses in-memory H2 for Quarkus startup, so these scenarios require neither Docker nor a PostgreSQL server.
