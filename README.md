# Golf Tracker

A comprehensive golf performance tracking application for logging rounds, analyzing scores, and visualizing playing statistics.

## Features

- **User Authentication**: Secure login and personalized profile management
- **Round Logging**: Record golf rounds with date, course name, total score, and hole-by-hole tracking
- **Performance Analytics**: Dashboard showing scoring trends, statistics, and performance metrics
- **Score History**: View and manage all recorded golf rounds
- **Course Management**: Track courses played and maintain course information
- **Statistical Analysis**: Analyze handicap trends, average scores, and performance patterns

## Tech Stack

- **Frontend**: React 19, TypeScript, TailwindCSS 4, shadcn/ui
- **Backend**: Express 4, tRPC 11, Node.js
- **Database**: MySQL with Drizzle ORM
- **Authentication**: Manus OAuth
- **Styling**: TailwindCSS with custom design tokens

## Project Structure

```
golf-tracker/
├── client/              # React frontend application
│   ├── src/
│   │   ├── pages/      # Page components
│   │   ├── components/ # Reusable UI components
│   │   ├── lib/        # Utilities and hooks
│   │   └── App.tsx     # Main app router
│   └── public/         # Static assets
├── server/             # Express backend and tRPC procedures
│   ├── routers.ts      # tRPC route definitions
│   ├── db.ts           # Database query helpers
│   └── _core/          # Core server infrastructure
├── drizzle/            # Database schema and migrations
└── package.json        # Project dependencies
```

## Getting Started

### Installation

```bash
pnpm install
```

### Database Setup

```bash
pnpm db:push
```

### Development

```bash
pnpm dev
```

The application will be available at `http://localhost:3000`

### Testing

```bash
pnpm test
```

## Database Schema

### Rounds Table
Stores golf round information including course, date, and total score.

### Scores Table
Tracks hole-by-hole scores for each round.

### Courses Table
Maintains course information and metadata.

## API Endpoints

All API endpoints are accessed through tRPC procedures under `/api/trpc`.

### Rounds Management
- `rounds.list` - Get all rounds for the current user
- `rounds.create` - Log a new golf round
- `rounds.delete` - Delete a round record

### Analytics
- `analytics.summary` - Get performance summary statistics
- `analytics.trends` - Get scoring trends over time

## Contributing

This project is part of a comprehensive health and wellness platform.

## License

MIT
