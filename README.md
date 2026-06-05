# Event Locator Backend

A RESTful API backend for an Event Locator application built with Node.js, Express, and MongoDB.

## Features

- Create, read, update, and delete events
- Filter and search events
- MongoDB integration with Mongoose ODM
- Error handling and validation
- CORS enabled for frontend integration

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB
- **ODM**: Mongoose
- **Development Tools**: Postman, Visual Studio Code

## Project Structure

```
Event Locator/
├── src/
│   ├── config/
│   │   └── db.js              # MongoDB connection
│   ├── controllers/
│   │   └── eventController.js # Event business logic
│   ├── middleware/
│   │   └── errorHandler.js    # Error handling
│   ├── models/
│   │   └── Event.js           # Event schema
│   ├── routes/
│   │   └── events.js          # Event endpoints
│   └── index.js               # Entry point
├── .env.example               # Environment variables template
├── .gitignore
├── package.json
└── README.md
```

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd "Event Locator"
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file based on `.env.example`:
```bash
cp .env.example .env
```

4. Update `.env` with your MongoDB URI:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/event-locator
NODE_ENV=development
```

## Running the Server

### Development Mode (with auto-reload)
```bash
npm run dev
```

### Production Mode
```bash
npm start
```

The server will start on `http://localhost:5000`

## API Endpoints

### Health Check
- **GET** `/health` - Check if server is running

### Events

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/events` | Create a new event |
| GET | `/events` | Get all events |
| GET | `/events/:id` | Get event by ID |
| PUT | `/events/:id` | Update event details |
| DELETE | `/events/:id` | Delete an event |

## Event Object

```json
{
  "_id": "ObjectId",
  "title": "String",
  "description": "String",
  "date": "Date",
  "time": "String (HH:MM format)",
  "location": "String",
  "category": "String (Music, Sports, Technology, Food, Art, Business, Other)",
  "organizer": "String",
  "attendees": "Number",
  "imageUrl": "String",
  "createdAt": "Timestamp",
  "updatedAt": "Timestamp"
}
```

## API Examples

### Create Event
```bash
POST /events
Content-Type: application/json

{
  "title": "Tech Conference 2024",
  "description": "Annual tech conference featuring latest innovations",
  "date": "2024-06-15",
  "time": "09:00",
  "location": "Convention Center, New York",
  "category": "Technology",
  "organizer": "TechCorp",
  "attendees": 500
}
```

### Get All Events
```bash
GET /events
```

### Get Event by ID
```bash
GET /events/64a1b2c3d4e5f6g7h8i9j0k1
```

### Update Event
```bash
PUT /events/64a1b2c3d4e5f6g7h8i9j0k1
Content-Type: application/json

{
  "title": "Tech Conference 2024 - Updated",
  "attendees": 600
}
```

### Delete Event
```bash
DELETE /events/64a1b2c3d4e5f6g7h8i9j0k1
```

## Testing with Postman

1. Import the endpoints into Postman
2. Set the base URL to `http://localhost:5000`
3. Test each endpoint with sample data

## Error Handling

The API returns appropriate HTTP status codes:
- `201` - Created
- `200` - Success
- `400` - Bad Request (validation error)
- `404` - Not Found
- `500` - Server Error

## Requirements

- Node.js (v14 or higher)
- MongoDB (local or cloud instance)
- npm or yarn

## Next Steps

1. Set up MongoDB (local or MongoDB Atlas)
2. Install dependencies: `npm install`
3. Start the server: `npm run dev`
4. Use Postman to test the API endpoints

## License

ISC
