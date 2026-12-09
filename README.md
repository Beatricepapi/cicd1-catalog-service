## Lab 7 - Docker and Data Persistence

I containerised the Catalog Service using a Dockerfile based on Eclipse Temurin Java 21. The Docker image was built as `cicd1-catalog-service:lab7`.

I created a `compose.yaml` file to run the Catalog Service on port 8081 and configured a named Docker volume, `catalog_data`, to store the H2 database files.

### Testing

1. **Docker image:** Successfully built `cicd1-catalog-service:lab7`.
2. **Docker Compose:** Successfully started the Catalog Service on port 8081.
3. **H2 database:** Created a Computers category with ID 1.
4. **POST /products:** Created a Laptop product with price 750 and category ID 1. Received HTTP 200 OK.
5. **H2 verification:** `SELECT * FROM PRODUCTS;` confirmed the Laptop was stored with category ID 1.
6. **Persistence test:** Restarted the Docker container using `docker compose restart`. After restarting, `GET /products` returned HTTP 200 OK and the Laptop product was still present.
The fiddle contains the completed SQL queries and the written answers as SQL comments.

## Lab 5 - JPQL Queries and JPA Relationships

This lab adds JPQL queries and a Product-to-Category JPA relationship to the Catalog Service.

### JPQL GET Endpoints

**Get products by minimum price:**

`GET http://localhost:8081/products/min-price?price=100`

Returns products costing at least 100.

**Get products by category:**

`GET http://localhost:8081/products/by-category?name=Computers`

Returns products belonging to the specified category.

### Create a Product with a Category

**Endpoint:** `POST http://localhost:8081/products`

Example JSON request:


```json
{
  "name": "Keyboard",
  "price": 79.99,
  "categoryId": 2
}
```


The `categoryId` must refer to an existing category in the H2 database. An invalid or missing `categoryId` returns HTTP 400.

### Result

The Catalog Service runs successfully in Docker, and the H2 database retains product data across container restarts using a Docker named volume.


## Lab 9 – Mockito and MockMvc

### Overview

In this lab, I added automated tests to the existing Catalog Service using Mockito and MockMvc.

### Tests implemented

**ProductServiceTest**
- returnsProductsAboveMinimumPrice
- returnsEmptyListWhenNoProductsQualify
- createsProductWithExistingCategory
- rejectsUnknownCategory

**ProductControllerTest**
- returnsProductsAsJson
- missingPriceReturnsBadRequest
- returnsProductsByCategory
- createsProductReturnsCreated

### How to run the tests

Open the Maven tool window in IntelliJ, expand Lifecycle and double-click test.

The tests can also be executed using:

`mvn test`

### Test results

- Tests run: 9
- Failures: 0
- Errors: 0
- Skipped: 0
- BUILD SUCCESS

All eight Lab 9 tests and the existing application test passed successfully.

### Application changes

I added the missing category search functionality and updated the HTTP response statuses to match the Lab 9 requirements. Product creation returns HTTP 201, while an unknown category returns HTTP 400.

### Reflection questions

**1. What is the difference between @Mock and @MockitoBean (or @MockBean)?**

@Mock creates a Mockito mock without starting Spring. @MockitoBean replaces a bean in the Spring application context with a Mockito mock.

**2. Why does ProductServiceTest mock two repositories?**

ProductService depends on ProductRepository and CategoryRepository. Mocking both allows the service logic to be tested without connecting to a real database.

**3. Why would an HTTP 200 assertion alone be insufficient for the minimum-price endpoint?**

HTTP 200 only confirms that the request was successful. The test must also check the returned JSON and verify that the service receives the correct minimum price.

**4. Why does the unknown-category test verify that save() is never called?**

An invalid category should prevent product creation. Verifying that save() is never called confirms that an invalid product is not saved.

**5. Would these tests detect an incorrect JPQL JOIN in ProductRepository? What type of test would be needed?**

No, because the repositories are mocked and the actual JPQL queries are not executed. A JPA integration test using @DataJpaTest and a test database would be needed to verify the query.