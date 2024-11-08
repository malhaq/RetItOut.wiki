# RentItOut: Backend API

Welcome to the **RentItOut** API documentation! This platform facilitates item rentals, making it easy for users to list and manage items for rent, such as tools, vehicles, and electronics. Built with **Node.js** and **MongoDB**, the project provides flexible rental durations and pricing models to meet user needs.

- **Project Repository**: [GitHub - malhaq/RentItOut](https://github.com/malhaq/RentItOut)
- **Technologies**: Node.js, Express, MongoDB (Mongoose)
- ** Postman : [Link](https://jaber-shareef-and-mohammad.postman.co/workspace/Jaber%2C-Shareef%2C-and-Mohammad-Wo~b600fcd2-0f27-49a4-b2ba-dde52f4a2f7e/folder/34422766-fae69549-c1d8-4e90-a8e3-23fa54f686ce)
# Setup and Installation

## Requirements

- Node.js
- MongoDB
- Git

## Installation Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/malhaq/RentItOut.git
   cd RentItOut
2. Install dependencies:
   ```bash
   npm install
3. Start the server:
   ```bash
   nodemon app

***

# API Usage

With the server running, use these endpoints to interact with the RentItOut platform.

## API Endpoints

| Method | Endpoint          | Description                       |
|--------|--------------------|-----------------------------------|
| GET    | `/api/items`      | Fetch all rentable items         |
| POST   | `/api/items`      | Add a new item                   |
| PUT    | `/api/items/:id`  | Update item details              |
| DELETE | `/api/items/:id`  | Remove an item from the database |

## Example Requests

1. ### List All Items (GET)
   ```bash
   curl http://localhost:3000/api/items

2. ### Create New Item (POST)
   ```bash
   curl -X POST -H "Content-Type: application/json" -d '{
     "name": "Electric Drill",
     "category": "Tools",
     "price": 5.0,
     "duration": "Hourly"
   }' http://localhost:3000/api/items

3. ### Update Item (PUT)
   ```bash
   curl -X PUT -H "Content-Type: application/json" -d '{
     "price": 6.0
   }' http://localhost:3000/api/items/{itemId}

4. ### Delete Item (DELETE)
   ```bash
   curl -X DELETE http://localhost:3000/api/items/{itemId}

5. Replace {itemId} with the actual ID of the item you want to delete.
   ```bash
   This code provides example requests with brief explanations, helping users understand how to interact with each endpoint


***

### Features and Roadmap

**Current Features**
* Create, view, update, and delete rental listings
* Flexible rental durations and pricing models
* RESTful API for managing rentable items

**Planned Enhancements**
* User authentication and authorization
* Rental history tracking
* Advanced filtering options

## **Contributing**
To contribute to RentItOut, please:
1. Fork the repository and create a new branch for your feature.
1. Make your changes, then test thoroughly.
1. Submit a pull request for review.

## **Guidelines**
1. Follow consistent code styling and commenting.
1. Document your contributions.