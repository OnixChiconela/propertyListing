Property Listing & Reservation API

A backend application for managing property listings, user accounts, reservations, and saved properties. Built with NestJS, TypeScript, Prisma, and MongoDB.

Overview

Property Listing is a REST API designed to support a property rental platform. It provides functionality for managing property listings, handling reservations, authenticating users, and organizing favorite properties.

The application follows a modular architecture using NestJS, separating business logic into dedicated modules and services.

Core Features

User Management

* User registration and account management.
* Password hashing using bcrypt.
* User retrieval and profile-related operations.

Authentication

* JWT-based authentication.
* HTTP-only cookie-based token storage.
* Login and logout endpoints.
* Current user retrieval through token verification.

Property Listings

* Create and manage property listings.
* Store property details, images, amenities, and house rules.
* Associate listings with their owners.
* Retrieve listings using multiple filtering criteria.
* Filter by category, location, capacity, and property characteristics.

Reservation Management

* Create reservations for available properties.
* Check existing reservations for overlapping dates.
* Retrieve reservations by user, property, or property owner.
* Delete reservations.

Favorites

* Add properties to a user’s favorites.
* Remove properties from favorites.
* Retrieve saved properties.

Architecture

The application follows a modular backend architecture, separating controllers, services, DTOs, and database access.

src/
├── auth/
│   ├── controllers/
│   ├── services/
│   ├── guards/
│   ├── middlewares/
│   └── utils/
├── users/
│   ├── controllers/
│   ├── services/
│   └── dtos/
├── listings/
│   ├── controller/
│   ├── services/
│   └── dtos/
├── reservation/
│   ├── controllers/
│   ├── services/
│   └── dto/
├── favorites/
│   ├── controllers/
│   └── services/
├── actions/
├── types/
├── app.module.ts
└── main.ts
prisma/
└── schema.prisma

Database Design

Prisma ORM is used to interact with MongoDB.

The data model includes:

* User: Account information, credentials, and relationships with listings and reservations.
* Listing: Property information, location, pricing, amenities, and ownership.
* Reservation: Booking dates, guest count, user, and associated property.
* Account: Account provider information.
* VerificationToken: Email verification token records.

Relationships are defined through Prisma’s data model, with MongoDB ObjectId references.

Technology Stack

Technology	Purpose
NestJS	Backend framework
TypeScript	Application development
Prisma ORM	Database access and data modeling
MongoDB	Database
JWT	Authentication
Passport	Authentication strategies
bcrypt	Password hashing
class-validator	Request validation
Jest	Testing

API

The API uses the /api global prefix.

Method	Endpoint	Description
POST	/api/users/create	Register a user
GET	/api/users	Retrieve users
POST	/api/auth/login	Authenticate a user
POST	/api/auth/logout	End the authenticated session
GET	/api/auth/status	Retrieve current user status
POST	/api/listings/createListing	Create a property listing
GET	/api/listings	Retrieve and filter listings
GET	/api/listings/:id	Retrieve a listing
DELETE	/api/listings/deleteListing/:id	Delete an owned listing
POST	/api/reservations/new-reservation	Create a reservation
GET	/api/reservations	Retrieve reservations
GET	/api/reservations/user-reservations	Filter reservations
POST	/api/favorites/new-favorite/:id	Add a favorite
DELETE	/api/favorites/delete-favorite/:id	Remove a favorite
GET	/api/favorites/favorite-listing	Retrieve favorite listings

Authentication-dependent operations use the JWT cookie.

Getting Started

Prerequisites

* Node.js
* npm
* MongoDB instance

Installation

Clone the repository:

git clone https://github.com/OnixChiconela/propertyListing.git
cd propertyListing

Install dependencies:

npm install

Environment Configuration

Create a .env file in the project root:

DATABASE_URL="your_mongodb_connection_string"
JWT_SECRET="your_secret_key"

Replace the placeholder values with your MongoDB connection string and a secure JWT secret.

Generate Prisma Client

npx prisma generate

Run the Application

Development mode:

npm run start:dev

Build the application:

npm run build

Testing

Run the available test suites:

# Unit tests
npm run test
# End-to-end tests
npm run test:e2e
# Test coverage
npm run test:cov

Future Improvements

* Expand automated testing for business logic and API endpoints.
* Improve reservation concurrency and validation.
* Complete email verification workflows.
* Strengthen authentication and authorization.
* Improve API documentation and error handling.

Author

Jose Chiconela

GitHub: https://github.com/OnixChiconela
