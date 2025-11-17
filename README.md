# Products Service Microservicio

Microservicio independiente de productos para Smash Order Restaurant.

## Requisitos

- Java 21
- Maven 3.9+
- PostgreSQL 16
- Docker (opcional)

## Estructura del Proyecto

```
microservice-products-service/
├── src/
│   ├── main/
│   │   ├── java/com/restaurant/products/
│   │   │   ├── ProductsServiceApplication.java
│   │   │   ├── config/
│   │   │   ├── controller/
│   │   │   ├── service/
│   │   │   ├── entity/
│   │   │   ├── dto/
│   │   │   └── repository/
│   │   └── resources/
│   │       └── application.yml
├── pom.xml
├── Dockerfile
└── README.md
```

## Instalación Local

### 1. Clonar el repositorio
```bash
git clone <url-del-repositorio>
cd microservice-products-service
```

### 2. Configurar base de datos
Crea una base de datos PostgreSQL:
```sql
CREATE DATABASE products_service_db;
CREATE USER products_user WITH PASSWORD 'products_password';
GRANT ALL PRIVILEGES ON DATABASE products_service_db TO products_user;
```

### 3. Compilar el proyecto
```bash
mvn clean install
```

### 4. Ejecutar localmente
```bash
mvn spring-boot:run
```

El servicio estará disponible en: `http://localhost:8002/products`

## Endpoints

### Crear Producto
```bash
POST /products/api/products
Content-Type: application/json

{
  "name": "Hamburguesa Clásica",
  "description": "Hamburguesa con queso y lechuga",
  "price": 8.99,
  "imageUrl": "http://example.com/image.jpg",
  "available": true,
  "categoryId": 1,
  "quantity": 50
}
```

### Obtener Producto
```bash
GET /products/api/products/{id}
```

### Obtener Todos los Productos
```bash
GET /products/api/products
```

### Obtener Productos Disponibles
```bash
GET /products/api/products/available
```

### Obtener Productos por Categoría
```bash
GET /products/api/products/category/{categoryId}
```

### Actualizar Producto
```bash
PUT /products/api/products/{id}
Content-Type: application/json

{
  "name": "Hamburguesa Premium",
  "description": "Hamburguesa gourmet",
  "price": 12.99,
  "available": true
}
```

### Eliminar Producto
```bash
DELETE /products/api/products/{id}
```

### Health Check
```bash
GET /products/actuator/health
```

## Docker

### Construir imagen
```bash
docker build -t microservice-products-service:1.0.0 .
```

### Ejecutar contenedor
```bash
docker run -p 8002:8002 \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://postgres:5436/products_service_db \
  -e SPRING_DATASOURCE_USERNAME=products_user \
  -e SPRING_DATASOURCE_PASSWORD=products_password \
  microservice-products-service:1.0.0
```

## Integración con Docker Compose

Ver el archivo `docker-compose.yml` del proyecto principal para integración con Kong y otros servicios.

## Configuración de Variables de Entorno

- `SPRING_DATASOURCE_URL`: URL de conexión a PostgreSQL
- `SPRING_DATASOURCE_USERNAME`: Usuario de base de datos
- `SPRING_DATASOURCE_PASSWORD`: Contraseña de base de datos
- `SERVER_PORT`: Puerto en el que corre el servicio

## Dependencias Principales

- Spring Boot 3.5.5
- Spring Data JPA
- PostgreSQL Driver
- Lombok

## License

MIT
