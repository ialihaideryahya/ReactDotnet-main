# ReactDotnet

A full-stack real estate application built with React and ASP.NET Core, allowing users to browse, add, edit, and bid on houses.

## Overview

ReactDotnet is a modern web application that demonstrates the integration of a React TypeScript frontend with an ASP.NET Core minimal API backend. The application implements a real estate platform where users can:

- View a list of available houses
- See detailed information about each property
- Add new house listings
- Edit existing house listings
- Place bids on properties

## Tech Stack

### Frontend
- **React 18** - UI library
- **TypeScript** - Type-safe JavaScript
- **React Router Dom** - Client-side routing
- **TanStack React Query** - Data fetching and state management
- **Axios** - HTTP client
- **Bootstrap 5** - CSS framework
- **Vite** - Build tool and development server

### Backend
- **ASP.NET Core** - Web API framework
- **Minimal API** - Lightweight API development approach
- **Entity Framework Core** - ORM for database operations
- **SQLite** - Local database
- **MiniValidation** - Lightweight validation for DTOs

## Project Structure

The project is organized into two main directories:

### `/api` - ASP.NET Core Backend
- RESTful API endpoints for houses and bids
- Entity Framework Core for data access
- SQLite database with seed data
- Repository pattern implementation

### `/ReactWeb` - React Frontend
- TypeScript-based React components
- React Router for navigation
- React Query for server state management
- Bootstrap for responsive UI
- Form handling and validation

## Features

- **House Listings**: Browse all available properties with images and key details
- **House Details**: View comprehensive information about each property
- **Property Management**: Add new properties and edit existing ones
- **Bidding System**: Place bids on properties of interest
- **Responsive Design**: Works on desktop and mobile devices

## Getting Started

### Prerequisites
- .NET 7.0 SDK or later
- Node.js 16.x or later
- npm or yarn

### Backend Setup
1. Navigate to the `/api` directory
2. Run `dotnet restore` to restore dependencies
3. Run `dotnet run` to start the API server

### Frontend Setup
1. Navigate to the `/ReactWeb` directory
2. Run `npm install` or `yarn` to install dependencies
3. Run `npm run dev` or `yarn dev` to start the development server

## API Endpoints

### Houses
- `GET /houses` - Get all houses
- `GET /house/{id}` - Get a specific house by ID
- `POST /houses` - Add a new house
- `PUT /houses` - Update an existing house
- `DELETE /houses/{id}` - Delete a house

### Bids
- `GET /house/{id}/bids` - Get all bids for a specific house
- `POST /house/{id}/bids` - Place a new bid on a house

## License

This project is open source and available under the [MIT License](LICENSE). 

