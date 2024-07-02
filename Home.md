Finance API with Neo4j - API Documentation
Overview
The Finance API with Neo4j is designed to leverage the power of graph databases for efficient financial data management and analysis. This API provides endpoints for creating, reading, updating, and deleting financial entities and relationships.

Base URL
arduino
Copy code
http://yourdomain.com/api/v1
Authentication
This API uses token-based authentication. Ensure to include the token in the Authorization header for all requests.

makefile
Copy code
Authorization: Bearer YOUR_ACCESS_TOKEN
Endpoints
1. Create a Financial Entity
Endpoint: POST /entities

Description: Creates a new financial entity (e.g., account, transaction).

Request Body:

json
Copy code
{
  "type": "Account",
  "properties": {
    "name": "Savings Account",
    "balance": 5000
  }
}
Response:

json
Copy code
{
  "id": "entity_id",
  "type": "Account",
  "properties": {
    "name": "Savings Account",
    "balance": 5000
  },
  "createdAt": "2024-07-02T12:34:56Z"
}
2. Get a Financial Entity
Endpoint: GET /entities/{id}

Description: Retrieves a financial entity by its ID.

Parameters:

id (path): The ID of the financial entity.
Response:

json
Copy code
{
  "id": "entity_id",
  "type": "Account",
  "properties": {
    "name": "Savings Account",
    "balance": 5000
  },
  "createdAt": "2024-07-02T12:34:56Z"
}
3. Update a Financial Entity
Endpoint: PUT /entities/{id}

Description: Updates a financial entity's properties.

Parameters:

id (path): The ID of the financial entity.
Request Body:

json
Copy code
{
  "properties": {
    "balance": 6000
  }
}
Response:

json
Copy code
{
  "id": "entity_id",
  "type": "Account",
  "properties": {
    "name": "Savings Account",
    "balance": 6000
  },
  "updatedAt": "2024-07-02T12:45:00Z"
}
4. Delete a Financial Entity
Endpoint: DELETE /entities/{id}

Description: Deletes a financial entity by its ID.

Parameters:

id (path): The ID of the financial entity.
Response:

json
Copy code
{
  "message": "Entity deleted successfully"
}
5. Create a Relationship
Endpoint: POST /relationships

Description: Creates a relationship between two financial entities.

Request Body:

json
Copy code
{
  "fromEntityId": "entity_id_1",
  "toEntityId": "entity_id_2",
  "type": "TRANSFER",
  "properties": {
    "amount": 1000,
    "date": "2024-07-02"
  }
}
Response:

json
Copy code
{
  "id": "relationship_id",
  "fromEntityId": "entity_id_1",
  "toEntityId": "entity_id_2",
  "type": "TRANSFER",
  "properties": {
    "amount": 1000,
    "date": "2024-07-02"
  },
  "createdAt": "2024-07-02T13:00:00Z"
}
6. Get Relationships of an Entity
Endpoint: GET /entities/{id}/relationships

Description: Retrieves all relationships of a financial entity.

Parameters:

id (path): The ID of the financial entity.
Response:

json
Copy code
[
  {
    "id": "relationship_id",
    "fromEntityId": "entity_id_1",
    "toEntityId": "entity_id_2",
    "type": "TRANSFER",
    "properties": {
      "amount": 1000,
      "date": "2024-07-02"
    },
    "createdAt": "2024-07-02T13:00:00Z"
  }
]
Error Handling
All error responses follow this structure:

json
Copy code
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Detailed error message"
  }
}
Example Errors
1. Unauthorized Access
Response:

json
Copy code
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Access token is missing or invalid"
  }
}
2. Entity Not Found
Response:

json
Copy code
{
  "error": {
    "code": "ENTITY_NOT_FOUND",
    "message": "The requested entity does not exist"
  }
}
3. Validation Error
Response:

json
Copy code
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request parameters or body are invalid"
  }
}
