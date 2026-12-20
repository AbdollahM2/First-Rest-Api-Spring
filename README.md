# Exercise 16 – Task 2: First REST API (tasks 2.A – 2.H)

This is the **final state** after 2.G: H2 database + Spring Data JPA, Swagger, and full CRUD.
`OldProductRepository` keeps the HashMap version from 2.A–2.F for reference.

Dependencies: Spring Web, H2 Database, Spring Data JPA, Spring Boot DevTools, and springdoc-openapi (Swagger).

> **Note on the Swagger version.** The slide uses `springdoc-openapi-starter-webmvc-ui` **2.0.0**.
> That version breaks on current Spring Boot 3.x: the app crashes when you open Swagger.
> The pom uses **2.8.13**, which matches Spring Boot 3.5.

## Run
Open `pom.xml` in IntelliJ as a project → Maven reload → run `FirstRestApiSpringApplication`.

* Swagger UI: http://localhost:8080/swagger-ui/index.html
* OpenAPI JSON: http://localhost:8080/v3/api-docs
* H2 console: http://localhost:8080/console. Set the JDBC URL to `jdbc:h2:mem:testdb`, user `sa`, empty password.
  Then run `SELECT * FROM PRODUCTS;`

## Test requests (Postman / Swagger / curl)
```
POST   http://localhost:8080/api/v1/products        body: {"name": "Laptop"}   -> 201 {"id":1,"name":"Laptop"}
GET    http://localhost:8080/api/v1/products/1                                 -> 200 {"id":1,"name":"Laptop"}
GET    http://localhost:8080/api/v1/products/99                                -> 404 {"message":"Product with 99 not found"}
PUT    http://localhost:8080/api/v1/products/1      body: {"name": "Phone"}    -> 200 {"id":1,"name":"Phone"}
GET    http://localhost:8080/api/v1/products                                   -> 200 [ ... ]
DELETE http://localhost:8080/api/v1/products/1                                 -> 204 (no body)
DELETE http://localhost:8080/api/v1/products/1                                 -> 404 (already deleted)
```
In Postman: Body → raw → JSON.

## Application in action (CRUD use cases)
All screenshots were taken from Swagger UI (`http://localhost:8080/swagger-ui/index.html`) while the application was running.

### Swagger UI – all endpoints
![Swagger UI overview](docs/screenshots/01-swagger-overview.png)

### Create – `POST /api/v1/products` → 201 Created
A new product is saved and returned with its generated id.

![Create product](docs/screenshots/02-create-product.png)

### Read one – `GET /api/v1/products/1` → 200 OK
![Get product by id](docs/screenshots/03-get-product-by-id.png)

### Read all – `GET /api/v1/products` → 200 OK
Two more products ("Phone" and "Monitor") were added before this request.

![Get all products](docs/screenshots/04-get-all-products.png)

### Update – `PUT /api/v1/products/2` → 200 OK
Product 2 is renamed from "Phone" to "Smartphone".

![Update product](docs/screenshots/05-update-product.png)

### Delete – `DELETE /api/v1/products/3` → 204 No Content
![Delete product](docs/screenshots/06-delete-product.png)

### Error handling – `GET /api/v1/products/3` after deleting it → 404 Not Found
`ProductExceptionAdvisor` turns `ProductNotFoundException` into a 404 with a clear message.

![Product not found](docs/screenshots/07-product-not-found.png)

### Read all after the changes
![Get all products after changes](docs/screenshots/08-get-all-after-changes.png)

### Data in the H2 database
`SELECT * FROM PRODUCTS;` in the H2 console (`http://localhost:8080/console`) shows the same state: product 2 updated and product 3 deleted.

![H2 database](docs/screenshots/09-h2-database.png)

## Stereotypes used (2.A)
* `@RestController` on `ProductController` handles HTTP and returns JSON.
* `@Service` on `ProductService` holds the business logic.
* `@Repository` on `ProductRepository` does data access. Spring also translates DB exceptions here.
* `@Component` on `ProductMapper` is a generic Spring bean. The other three are specialised `@Component`s.
* `@Indexed` is a meta-annotation that all stereotypes carry. It lets build-time component indexing find them faster.

Spring creates one bean per class and injects them through constructors: controller ← service ← repository + mapper.

## Flow of a POST (2.A)
1. `ProductController.create()` receives the request. `@RequestBody` makes Jackson turn the JSON body into a `ProductRequest`.
2. `ProductService.create()`: the mapper turns `ProductRequest` into a `Product`, `productRepository.save()` stores it and returns it with an id, and the mapper turns `Product` into a `ProductResponse`.
3. The controller wraps it in `ResponseEntity` with status **201 Created**.

## Flow of a GET by id (2.C / 2.D)
* `@GetMapping("/{id}")` + `@PathVariable Long id` bind the number in the URL to the parameter (same name `id`).
* The service calls `findById(id)`, which returns an `Optional<Product>`, then `orElseThrow(...)`.
* In 2.C the code used `RuntimeException::new`, so a missing id gave **500 Internal Server Error**.
* In 2.D, `ProductExceptionSupplier.productNotFound(id)` throws `ProductNotFoundException`.
  The `@ControllerAdvice` class `ProductExceptionAdvisor` catches it, and `@ExceptionHandler`
  + `@ResponseStatus(NOT_FOUND)` + `@ResponseBody` return **404** with an `ErrorMessageResponse` JSON.

## PUT / GET all / DELETE (2.E, 2.F)
* PUT: find the product (or 404), copy the new name onto it with `toProduct(product, request)`, then save.
  In the HashMap repository, `setId()` updates an entity that has an id and creates one that has none.
* GET all: `findAll()` → `stream().map(toProductResponse)` → list → **200**. An empty DB gives `[]`, not an error.
* DELETE: find first (404 if missing), then `deleteById()` → **204 No Content**.

## Answer to the question in 2.G
*Why does `ProductService` compile and work when `ProductRepository` is an empty interface?*

`ProductRepository extends JpaRepository<Product, Long>`. `JpaRepository`, through `ListCrudRepository`,
`CrudRepository`, `PagingAndSortingRepository` and others, already **declares** `save`, `findById`, `findAll`, `deleteById`, `count`, and more.
Our interface inherits those declarations, so the compiler is satisfied.
At runtime Spring Data JPA finds the interface when the app starts and builds a **proxy implementation** of it.
The proxy is backed by `SimpleJpaRepository`, which uses Hibernate's `EntityManager` to run the SQL.
That proxy is registered as a bean and injected into `ProductService`. We never write the implementation ourselves.
The generic parameters tell Spring which entity (`Product`) and which id type (`Long`) to use.
With `logging.level.org.hibernate.SQL=DEBUG` you can watch the generated `insert`, `select`, `update` and `delete` statements in the console.
