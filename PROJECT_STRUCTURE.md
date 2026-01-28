# Golf Tracker - Project Structure

## Overview

Golf Tracker is a full-stack web application for tracking golf performance, analyzing scores, and visualizing playing statistics.

## Architecture

### Frontend
- React 19 with TypeScript for type-safe component development
- TailwindCSS 4 for responsive styling
- shadcn/ui for accessible, pre-built components
- tRPC React Query integration for type-safe API calls

### Backend
- Express 4 server with tRPC for RPC procedures
- MySQL database with Drizzle ORM for type-safe queries
- Manus OAuth for secure authentication
- Session management with JWT

### Database
- Users table: User profiles and authentication
- Golf Rounds table: Round information (date, course, score)
- Hole Scores table: Individual hole scores for each round
- Courses table: Golf course information and metadata

## Key Features

### 1. Round Logging
Users can log golf rounds with:
- Date of play
- Course name and information
- Total score
- Hole-by-hole scoring (18 holes)
- Weather conditions and notes

### 2. Performance Analytics
Dashboard displays:
- Average score trends
- Best and worst rounds
- Handicap calculations
- Performance by course
- Seasonal statistics

### 3. Score History
- View all recorded rounds
- Filter by date range
- Sort by score, course, or date
- Export round data

### 4. Course Management
- Track courses played
- Course statistics
- Course ratings and slope

## Data Models

### User
```typescript
{
  id: number
  openId: string (unique)
  name: string
  email: string
  role: 'user' | 'admin'
  createdAt: Date
  updatedAt: Date
}
```

### GolfRound
```typescript
{
  id: number
  userId: number (foreign key)
  courseId: number (foreign key)
  date: Date
  totalScore: number
  notes: string
  createdAt: Date
  updatedAt: Date
}
```

### HoleScore
```typescript
{
  id: number
  roundId: number (foreign key)
  holeNumber: number (1-18)
  score: number
  createdAt: Date
}
```

### Course
```typescript
{
  id: number
  name: string
  location: string
  holeCount: number (9 or 18)
  par: number
  rating: number
  slope: number
  createdAt: Date
}
```

## API Procedures

### Rounds Router
- `rounds.list(filters?)` - Get user's golf rounds
- `rounds.create(data)` - Log a new round
- `rounds.get(id)` - Get specific round details
- `rounds.delete(id)` - Delete a round

### Courses Router
- `courses.list()` - Get all courses
- `courses.create(data)` - Add a new course
- `courses.get(id)` - Get course details

### Analytics Router
- `analytics.summary()` - Get performance summary
- `analytics.trends(timeframe)` - Get scoring trends
- `analytics.courseStats(courseId)` - Get stats for specific course

## Development Workflow

1. **Schema Updates**: Edit `drizzle/schema.ts` and run `pnpm db:push`
2. **Database Helpers**: Add query functions in `server/db.ts`
3. **API Procedures**: Define tRPC procedures in `server/routers.ts`
4. **Frontend**: Create React components in `client/src/pages/` and `client/src/components/`
5. **Testing**: Write tests in `server/*.test.ts`

## Deployment

The application is designed to be deployed on Manus hosting platform with:
- Automatic SSL/TLS
- Custom domain support
- Database backups
- Environment variable management

## Future Enhancements

- Mobile app for on-course scoring
- GPS integration for course mapping
- Social features for comparing scores
- Tournament management
- Handicap tracking and USGA integration
- Advanced statistical analysis
