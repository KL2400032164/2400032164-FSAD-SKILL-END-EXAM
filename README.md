# Shipment Management API

A Spring Boot REST API application for managing shipments using JPA with an H2 in-memory database.

## Features

- **POST** - Add a new shipment (Shipment ID must be provided manually)
- **PUT** - Update an existing shipment
- **GET** - Retrieve all shipments or a specific shipment by ID
- **DELETE** - Remove a shipment by ID

## Project Structure

```
shipment-api/
├── pom.xml
├── mvnw
├── src/main/java/com/shipment/api/
│   ├── ShipmentApiApplication.java      # Main application entry point
│   ├── controller/
│   │   └── ShipmentController.java      # REST API endpoints
│   ├── model/
│   │   └── Shipment.java                # JPA Entity
│   ├── repository/
│   │   └── ShipmentRepository.java      # Data access layer
│   ├── service/
│   │   └── ShipmentService.java         # Business logic
│   └── exception/
│       └── GlobalExceptionHandler.java  # Global exception handling
└── src/main/resources/
    └── application.properties           # Application configuration
```

## Shipment Entity

The Shipment entity includes the following fields:
- **shipmentId** (Long) - Unique identifier (must be provided manually, not auto-generated)
- **name** (String) - Name of the shipment (required)
- **shipmentDate** (LocalDate) - Date of shipment (required)
- **status** (String) - Status of shipment (required) - e.g., PENDING, IN_TRANSIT, DELIVERED
- **origin** (String) - Origin location
- **destination** (String) - Destination location
- **weight** (Double) - Weight of the shipment
- **description** (String) - Additional description
- **createdAt** (LocalDateTime) - Auto-generated timestamp
- **updatedAt** (LocalDateTime) - Auto-updated timestamp

## Building the Application

```bash
./mvnw clean package
```

## Running the Application

```bash
./mvnw spring-boot:run
```

The application will start on `http://localhost:8080`

## API Endpoints

### 1. Add Shipment (POST)

**Endpoint:** `POST /api/shipments`

**Request Body:**
```json
{
    "shipmentId": 1001,
    "name": "Electronics Shipment",
    "shipmentDate": "2026-02-05",
    "status": "PENDING",
    "origin": "New York",
    "destination": "Los Angeles",
    "weight": 25.5,
    "description": "Electronic components for manufacturing"
}
```

**Response:** HTTP 201 Created with the created shipment

### 2. Update Shipment (PUT)

**Endpoint:** `PUT /api/shipments/{shipmentId}`

**Path Variable:** `shipmentId` - The ID of the shipment to update

**Request Body:**
```json
{
    "shipmentId": 1001,
    "name": "Electronics Shipment - Updated",
    "shipmentDate": "2026-02-05",
    "status": "IN_TRANSIT",
    "origin": "New York",
    "destination": "Los Angeles",
    "weight": 25.5,
    "description": "Electronic components for manufacturing"
}
```

**Response:** HTTP 200 OK with the updated shipment

### 3. Get All Shipments (GET)

**Endpoint:** `GET /api/shipments`

**Response:** HTTP 200 OK with a list of all shipments

### 4. Get Shipment by ID (GET)

**Endpoint:** `GET /api/shipments/{shipmentId}`

**Response:** HTTP 200 OK with the shipment details

### 5. Delete Shipment (DELETE)

**Endpoint:** `DELETE /api/shipments/{shipmentId}`

**Response:** HTTP 204 No Content

## Sample cURL Commands

### Add a Shipment
```bash
curl -X POST http://localhost:8080/api/shipments \
  -H "Content-Type: application/json" \
  -d '{
    "shipmentId": 1001,
    "name": "Electronics Shipment",
    "shipmentDate": "2026-02-05",
    "status": "PENDING",
    "origin": "New York",
    "destination": "Los Angeles",
    "weight": 25.5,
    "description": "Electronic components"
  }'
```

### Update a Shipment
```bash
curl -X PUT http://localhost:8080/api/shipments/1001 \
  -H "Content-Type: application/json" \
  -d '{
    "shipmentId": 1001,
    "name": "Electronics Shipment - Updated",
    "shipmentDate": "2026-02-05",
    "status": "IN_TRANSIT",
    "origin": "New York",
    "destination": "Los Angeles",
    "weight": 25.5,
    "description": "Electronic components"
  }'
```

### Get All Shipments
```bash
curl -X GET http://localhost:8080/api/shipments
```

## H2 Database Console

The H2 console is enabled and available at:
`http://localhost:8080/h2-console`

**Connection Settings:**
- JDBC URL: `jdbc:h2:mem:shipmentdb`
- Username: `sa`
- Password: (leave blank)

## Validation

The API includes validation for required fields:
- `shipmentId` must not be null
- `name` must not be blank
- `shipmentDate` must not be null
- `status` must not be blank

If validation fails, a 400 Bad Request response is returned with error details.

## Error Handling

The application includes a global exception handler that provides meaningful error responses for:
- Validation errors (400 Bad Request)
- Illegal arguments such as null ID or duplicate ID (400 Bad Request)
- Not found errors (400 Bad Request)
- Internal server errors (500 Internal Server Error)# 2400032164-FSAD-SKILL-END-EXAM
