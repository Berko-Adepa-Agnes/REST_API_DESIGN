# REST_API_DESIGN.md

## Executive Summary

InventoryPro functions as a REST API, enabling African nations to exchange imported goods, including clothing, vehicles, and various other commodities.  
The system provides users with tools to track suppliers, products, shipments, and store inventory levels.  
The system allows businesses to track their inventory, which enables them to enhance their supply chain operations.  
The design follows REST principles to create a clear, intuitive, and scalable solution for both mobile and web clients.

---

## Business Domain Analysis

### Primary Business Entities
- **Products**: Items like clothes, cars, and other goods that customers import. This resource is key for inventory management.  
- **Suppliers**: Businesses or individuals providing goods for import. They are essential for sourcing and tracking products.  
- **Shipments**: Tracks goods in transit across countries. Includes details about routes, customs, and delivery.  
- **Stores/Locations**: Warehouses, stores, or ports where goods are stored or received.

---

### Key Relationships

| Relationship                   | From      | To       | Cardinality | Notes                            |
|-------------------------------|-----------|----------|-------------|---------------------------------|
| The supplier provides products | Supplier  | Product  | 1-N         | One supplier can offer many products |
| Shipments contain products    | Shipment  | Product  | N-M         | Shipments can have multiple products |
| Products stored in locations  | Product   | Location | N-M         | Products can be stored in many locations |

---

### Critical Business Operations
- Add new products and track their stock levels.  
- Record and monitor shipments between African countries.  
- Link suppliers with their products for sourcing.  
- View inventory per location to improve imports.

---

### Data Attributes Per Entity

| Entity    | Attribute         | Type     | Required | Notes                         |
|-----------|------------------|----------|----------|------------------------------|
| **Product** | id               | UUID     | Yes      | Unique identifier            |
|           | name             | string   | Yes      | Name of the product          |
|           | category         | string   | Yes      | Category (car, clothes, etc.)|
|           | price            | number   | Yes      | Price in USD                 |
|           | stock_quantity   | number   | Yes      | Number available             |
| **Supplier**| id              | UUID     | Yes      | Unique identifier            |
|           | name             | string   | Yes      | Supplier name                |
|           | country          | string   | Yes      | Country of operation         |
| **Shipment**| id              | UUID     | Yes      | Unique identifier            |
|           | status           | string   | Yes      | Pending, In Transit, Delivered |
|           | departure_date   | datetime | Yes      | Date shipment leaves         |
|           | arrival_date     | datetime | No       | Date shipment arrives        |
| **Location**| id              | UUID     | Yes      | Unique identifier            |
|           | name             | string   | Yes      | Store or warehouse name      |
|           | country          | string   | Yes      | Country of the location      |

---

## Resource Specifications

### Products (/products)
**Description:** Represents all goods available for import.

| Name            | Type   | Required | Constraints        |
|-----------------|--------|----------|-------------------|
| id              | UUID   | Yes      | Auto-generated    |
| name            | string | Yes      | Max 255 chars     |
| category        | string | Yes      | Predefined values |
| price           | number | Yes      | Positive numbers  |
| stock_quantity  | number | Yes      | ≥ 0               |

**Relationships:**
- Many-to-one with Supplier.  
- Many-to-many with Shipments.  

**Business Rules:**
- Price must be positive.  
- Stock cannot be negative.  

---

### Suppliers (/suppliers)
**Description:** Details of businesses or individuals supplying goods.

**Attributes:**
- id: UUID, required  
- name: string, required  
- country: string, required  

**Business Rules:**
- Each supplier must have at least one contact method (future field).

---

### Shipments (/shipments)
**Description:** Tracks goods in transit between African countries.

**Attributes:**
- id: UUID, required  
- status: Enum (Pending, In Transit, Delivered)  
- departure_date: datetime  
- arrival_date: datetime  

**Business Rules:**
- Cannot mark Delivered without arrival_date.

---

### Locations (/locations)
**Description:** Represents ports, warehouses, and stores where goods are received.

**Attributes:**
- id: UUID, required  
- name: string  
- country: string  

---

## Endpoint Documentation

### Products

| Resource | Operation | HTTP   | URI                | Request Body               | Success Response | Error Responses |
|----------|-----------|--------|-------------------|---------------------------|-----------------|----------------|
| Product  | List      | GET    | /products         | —                         | 200 + list      | 400, 500       |
| Product  | Retrieve  | GET    | /products/{id}    | —                         | 200 + product   | 404, 500       |
| Product  | Create    | POST   | /products         | {name, category, ...}     | 201 + resource  | 400, 409       |
| Product  | Update    | PUT    | /products/{id}    | {fields}                 | 200/204         | 404, 422       |
| Product  | Delete    | DELETE | /products/{id}    | —                         | 204             | 404, 409       |

---

### Suppliers

| Resource  | Operation | HTTP   | URI                | Request Body     | Success Response | Error Responses |
|-----------|-----------|--------|-------------------|-----------------|-----------------|----------------|
| Supplier  | List      | GET    | /suppliers        | —               | 200 + list      | 400, 500       |
| Supplier  | Retrieve  | GET    | /suppliers/{id}   | —               | 200 + supplier  | 404, 500       |
| Supplier  | Create    | POST   | /suppliers        | {name, country} | 201 + resource  | 400, 409       |
| Supplier  | Update    | PUT    | /suppliers/{id}   | {fields}       | 200/204         | 404, 422       |
| Supplier  | Delete    | DELETE | /suppliers/{id}   | —               | 204             | 404, 409       |

---

### Shipments

| Resource  | Operation | HTTP   | URI                | Request Body                     | Success Response | Error Responses |
|-----------|-----------|--------|-------------------|---------------------------------|-----------------|----------------|
| Shipment  | List      | GET    | /shipments        | —                               | 200 + list      | 400, 500       |
| Shipment  | Retrieve  | GET    | /shipments/{id}   | —                               | 200 + shipment  | 404, 500       |
| Shipment  | Create    | POST   | /shipments        | {status, departure_date, ...}   | 201 + resource  | 400, 409       |
| Shipment  | Update    | PUT    | /shipments/{id}   | {fields}                       | 200/204         | 404, 422       |
| Shipment  | Delete    | DELETE | /shipments/{id}   | —                               | 204             | 404, 409       |

---

### Locations

| Resource  | Operation | HTTP   | URI                | Request Body       | Success Response | Error Responses |
|-----------|-----------|--------|-------------------|-------------------|-----------------|----------------|
| Location  | List      | GET    | /locations        | —                 | 200 + list      | 400, 500       |
| Location  | Retrieve  | GET    | /locations/{id}   | —                 | 200 + location  | 404, 500       |
| Location  | Create    | POST   | /locations        | {name, country}   | 201 + resource  | 400, 409       |
| Location  | Update    | PUT    | /locations/{id}   | {fields}         | 200/204         | 404, 422       |
| Location  | Delete    | DELETE | /locations/{id}   | —                 | 204             | 404, 409       |

---

## Advanced Features

- **Bulk Upload:** `/products:bulk-create` for uploading many products at once.  
- **Search:** `/products/search?q=clothes` for keyword search.  
- **Shipment Tracking:** `/shipments/{id}/status` for tracking shipment progress.  
- **Products by Supplier:** `/suppliers/{id}/products` to list all products from a supplier.  

---

## Design Rationale

- RESTful resource-oriented URIs with plural nouns.  
- UUID identifiers for global uniqueness.  
- Versioning through the `/api/v1` path.  
- RFC 7807 error response format for consistency.  
- Pagination (`page`, `page_size`) and filtering are supported.  
- Data validation: prices positive, stock non-negative.  
- Security: endpoints secured with token-based authentication (planned feature).  

---

## AI Usage Statement

I created this design document myself based on my idea for simplifying imports between African countries. I used **ChatGPT** only to better understand the assignment structure and REST API design principles.
