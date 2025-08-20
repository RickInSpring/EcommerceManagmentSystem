# E-Commerce Project

A Spring Boot based e-commerce application with product search capabilities.

---

## Features

- Product management system
- Advanced search functionality:
  - Search by product name
  - Search by description
  - Search by brand
  - Search by category
- RESTful API endpoints
- JPA/Hibernate integration

---

## Technical Stack

- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- RESTful APIs

---

## Project Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/
│   │       └── zegreus/
│   │           └── ecom_proj/
│   │               ├── model/
│   │               │   └── Product.java
│   │               └── repo/
│   │                   └── ProductRepo.java
```

---

## Setup and Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/ecom-proj.git
   cd ecom-proj
   ```

2. **Configure database settings** in `src/main/resources/application.properties`.

3. **Run the application**
   ```bash
   ./mvnw spring-boot:run
   ```

   The application will start on: [http://localhost:8080](http://localhost:8080)

---

## API Documentation

### Product Search
**Endpoint:**  
```
GET /api/products/search?keyword={searchTerm}
```

**Description:**  
Searches products by **name, description, brand, or category**.

**Example:**  
```bash
curl "http://localhost:8080/api/products/search?keyword=laptop"
```

---

## Database Schema

### Product Table
| Field       | Type     | Constraints     |
|-------------|----------|-----------------|
| id          | Integer  | Primary Key     |
| name        | String   | Not Null        |
| description | String   |                 |
| brand       | String   |                 |
| category    | String   |                 |

---

## Contributing

1. Fork the repository  
2. Create your feature branch (`git checkout -b feature/my-feature`)  
3. Commit your changes (`git commit -m "Add my feature"`)  
4. Push to the branch (`git push origin feature/my-feature`)  
5. Create a new Pull Request  

---


