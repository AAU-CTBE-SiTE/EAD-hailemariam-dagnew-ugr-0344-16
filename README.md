# Spring Boot Actuators & Spring Boot Admin Server Lab

Microservice observability and order persistence lab built with **Java 23**, **Spring Boot 4.2.0**, **Spring Boot Admin 4.2.0**, **Maven**, and **MongoDB**[cite: 1, 2, 13].

## Services & Architecture

- **OrderService (`http://localhost:8081`)**: RESTful microservice for customer orders (`Orders`, `OrderRepo`, `OrderService`, `OrderController`) backed by MongoDB and exposing Spring Boot Actuator endpoints[cite: 8, 9, 10, 14].
- **Admin Server (`http://localhost:8888`)**: Spring Boot Admin dashboard (`AdminserverApplication` with `@EnableAdminServer`) using basic authentication (`root` / `root`) to monitor registered services[cite: 2, 20, 21].

## Configuration Highlights

### `OrderService/src/main/resources/application.properties`
- Runs on port `8081` with MongoDB configured (`mongodb://localhost:27017/orderdb`)[cite: 8, 14].
- Exposes Actuator web endpoints (`management.endpoints.web.exposure.include=*`, `management.endpoints.web.base-path=/actuator`)[cite: 14].
- Enables detailed health checks (`management.endpoint.health.show-details=always`) and `/actuator/info` properties (`Order Service`, `v1.0.0`, `developer: Haile`)[cite: 14, 31].
- Registers with the Admin Server via `spring.boot.admin.client.url=http://localhost:8888`[cite: 20, 21].

### `adminserver/src/main/resources/application.properties`
- Runs on port `8888` (`spring.application.name=admin-server`) with credentials `root` / `root` and Actuator endpoints exposed[cite: 20].

## Endpoints

### Order Endpoints (`:8081`)
- `POST /api/orders` — Create an order (`{"customerId": "103", "product": "Macbook", "amount": 89.0}`)[cite: 9, 10, 35]
- `GET /api/orders/allorders` — List all orders[cite: 8, 9]
- `GET /api/orders/customer/{customerId}` — List orders by customer ID[cite: 8, 9]
- `PUT /api/orders/{id}` — Update an order by ID[cite: 9, 10]
- `DELETE /api/orders/{id}` — Delete an order by ID[cite: 10]

### Actuator Endpoints (`:8081`)
- `GET /actuator` — Discovery links for exposed Actuator endpoints[cite: 15, 29]
- `GET /actuator/info` — Application metadata and custom `developer` property[cite: 14, 15, 31]
- `GET /actuator/health` — Health status and component details (`diskSpace`, `livenessState`, `mongo`, `ping`, `readinessState`, `ssl`)[cite: 30]
- `GET /actuator/beans` — Spring beans registered in the context[cite: 16, 32]
- `GET /actuator/metrics/jvm.memory.used` — JVM memory usage metric[cite: 17, 33]

## Verification & Screenshots

- **Create Order (`POST /api/orders`)**
  ![POST Order](./assets/postman-post-order.png)[cite: 35, 37]

- **Actuator Discovery (`/actuator`)**
  ![Actuator Discovery](./assets/postman-post-acculator.png)[cite: 29, 37]

- **Actuator Health (`/actuator/health`)**
  ![Actuator Health](./assets/postman-post-health.png)[cite: 30, 37]

- **Actuator Info (`/actuator/info`)**
  ![Actuator Info](./assets/postman-post-info.png)[cite: 31, 37]

- **Actuator Beans (`/actuator/beans`)**
  ![Actuator Beans](./assets/postman-post-acculator.beans.png)[cite: 32, 37]

- **Actuator JVM Memory Used (`/actuator/metrics/jvm.memory.used`)**
  ![Actuator JVM Memory Used](./assets/postman-post-acutator.memoreyused)[cite: 33, 37]
