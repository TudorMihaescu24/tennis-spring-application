# Tennis Tournament Manager

A full-stack app for running small knockout tennis tournaments. Players and a referee sign up for a tournament. Once it has four players and a referee, the backend shuffles the players into two semifinals and a final, and the referee enters the scores as the matches are played. It has a Spring Boot REST API with a PostgreSQL database and a Next.js frontend.

![Admin view of all matches](docs/screenshots/admin-matches.png)

| Referee: entering scores | Player: joined tournaments |
|---|---|
| ![Referee score page](docs/screenshots/referee-score.png) | ![Player tournaments](docs/screenshots/player-tournaments.png) |

| Admin: users | Login |
|---|---|
| ![Admin users list](docs/screenshots/admin-users.png) | ![Login page](docs/screenshots/login.png) |

## Roles

| Role | What they can do |
|---|---|
| Player | Register, browse tournaments, join one, see their match schedule |
| Referee | Register, join tournaments, see assigned matches and players, enter scores |
| Admin | Manage users, create and delete tournaments, view all matches, export matches to CSV |

Authentication uses JWT. Spring Security enforces the role checks on the API, and the Next.js middleware protects the matching routes on the frontend.

## Tech

Backend: Java 17, Spring Boot 3.4 (Web, Security, Data JPA, Validation), jjwt, Lombok, PostgreSQL.

Frontend: Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/ui (Radix), react-hook-form, zod.

The frontend also has an admin page for approving join requests. The backend endpoints it calls (`/api/tournament/pending-players`, `accept`, `deny`) are not in this repo yet.

## Running locally

1. Create a PostgreSQL database called `tennis-spring` and set your credentials in `tennis-backend/src/main/resources/application.properties`. Hibernate creates the tables on first start.

2. Start the API (port 5000):

   ```bash
   cd tennis-backend
   ./mvnw spring-boot:run
   ```

3. Start the frontend (port 3000):

   ```bash
   cd tennis-frontend
   npm install
   npm run dev
   ```

## API overview

| Prefix | Endpoints |
|---|---|
| `/api/auth` | `register/player`, `register/referee`, `login`, `logout`, `me` |
| `/api/tournament` | list, create, delete, join as player or referee, list joined |
| `/api/match` | list (all, per player, per referee), get one, update score, `download` (CSV export) |
| `/api/player`, `/api/referee`, `/api/user` | profile read and update, admin user management |

## Layout

```
tennis-backend/src/main/java/ro/sd/tennis/
  config/       security and CORS
  controller/   REST controllers
  service/      business logic, JWT, CSV export
  models/ dto/ repository/ enums/
tennis-frontend/app/
  (auth)/       login and register
  admin/ player/ referee/ profile/   role dashboards
```
