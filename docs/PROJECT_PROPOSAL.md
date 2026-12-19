# Project Proposal: Reality Match

- **Project Name:** Reality Match
- **Student Name:** Daniel Reibarkh
- **Course:** Software Engineering — 12th Grade (883589)

---

## 1. Project Overview & Idea
I want to build a web platform where people around the world can organize and reserve offline board and strategy games (such as chess, Connect Four, etc.) in public places like parks. Users will be able to schedule a game against a friend, find new opponents, and register for local tournaments. In Stage 2 (Post-MVP), a video/audio call room fallback will also be provided for scheduled matches affected by bad weather (such as rain), allowing players to connect remotely without board monitoring or AI.

For the first version (**MVP**), the core features will be:
- Creating and managing user accounts.
- Registering and scheduling offline games (preventing double-bookings for the same location and time).
- A working ELO rating system that updates based on match results.

---

## 2. The Problem & Target Audience
- **Users (Hypothesis to be verified):** Finding a suitable time and place to play an offline game against a friend takes a lot of coordination, as both players may have conflicting schedules. To find a new opponent, a player currently has to search through scattered social media groups without any guarantee of finding someone suitable. Additionally, because there is no shared schedule for public venues, two pairs of players can accidentally plan a match at the same place and time, causing conflicts.
- **Organizers (Stage 2 / Post-MVP) (Hypothesis to be verified):** Organizing a local tournament requires manually finding and reserving a venue and inviting players across different channels.
- **Admins (Hypothesis to be verified):** Without centralized moderation tools, it is difficult to track rule violations, cancel problematic matches or tournaments, and manage abusive users efficiently.

---

## 3. Main Users (Roles)
- **User (Regular Player) [MVP]:** Wants to quickly find a suitable opponent and choose an available place and time for an offline game.
- **Organizer (Stage 2 / Post-MVP):** Wants to easily create and manage tournaments without spending excessive time searching for venues and manually announcing events to players.
- **Admin [MVP]:** Wants to maintain order on the platform conveniently and efficiently (can block violating user accounts, cancel invalid games, and manage permissions).

---

## 4. Core Actions (Main Use Cases)
- **Schedule / Play an offline game (User):** Choose a location and time slot to play with a friend or find an opponent; the system confirms the reservation if the slot is free or rejects it if a game is already scheduled there.
- **View completed games (User):** Browse and review past games played between users, including match results and optional recorded moves.
- **Moderate platform activity (Admin):** Block abusive accounts or cancel invalid games to keep the platform safe and orderly.

---

## 5. Data & Database Structure (4 Core Tables + 1 Junction Table)
The system will use a relational database consisting of 4 core data tables and 1 junction table:

1. **Users:** Stores `user_id` (PK), full name, email, password hash, nickname, role/status (`User`, `Organizer`, or `Admin`), ELO ratings per game type, `is_banned` flag, and `last_profile_update` timestamp.
2. **Locations:** Stores `location_id` (PK), venue name, exact street address, map coordinates (latitude/longitude), user ratings/comments, and popularity count (total games played at the venue).
3. **Games:** Stores `game_id` (PK), references to the two players (`player1_id`, `player2_id` — FKs to `Users`), their ELO ratings at the time of the match, `location_id` (FK to `Locations`), scheduled date/time, game status (`upcoming`, `completed`, `disputed` [Stage 2 / Post-MVP], or `cancelled`), `player1_submitted_result`, `player2_submitted_result`, `dispute_reason` [Stage 2 / Post-MVP], `submitted_at` timestamp, game data (optional recorded moves, winner), and an optional `tournament_id` [Stage 2 / Post-MVP] (FK to `Tournaments`, `NULL` for standalone games).
4. **Tournaments (Stage 2 / Post-MVP):** Stores `tournament_id` (PK), `organizer_id` (FK to `Users`), `location_id` (FK to `Locations`), date/time, `min_elo`, `max_elo`, `max_participants`, `winner_id` (FK to `Users`), and final standings/points.
5. **Tournament_Participants (Junction Table) (Stage 2 / Post-MVP):** Resolves the many-to-many relationship between `Users` and `Tournaments`, storing `tournament_id` (FK), `user_id` (FK), registration status, and individual tournament score.

---

## 6. Selected Extensions
Following the course guidelines (2 extensions from Group A + 2 extensions from Group B):

- **Group A (Core Extensions):**
  1. **Asynchronous database operations on the server:** Handling database queries asynchronously in the background without blocking server threads, including proper result handling and error recovery.
  2. **Maps and geolocation integration:** Displaying offline game venues on an interactive map and allowing users to view and select locations geographically.

- **Group B (Supplementary Extensions):**
  1. **Saving and loading data in JSON files:** Exporting and importing system data (e.g., match records or venue lists) in JSON format in addition to the relational database.
  2. **SQL Injection protection with tests:** Using parameterized queries for all database operations, supported by documentation and automated tests verifying that malicious SQL inputs are safely blocked.

*Note on Stage 2 / Post-MVP Video Call Room:* In Stage 2, remote match fallback for bad weather will be integrated via Angular-compatible third-party libraries/SDKs (e.g., Jitsi Meet External API / WebRTC wrapper libraries compatible with Angular without conflicting with Angular's zone/change-detection lifecycle, avoiding custom media servers).

---

## 7. Technical Challenges & Feasibility Check
- **Main Challenges:** Implementing asynchronous database operations on the server and integrating maps/geolocation features. Both are unfamiliar technologies and serve as core pillars of the platform.
- **Feasibility Check:** Before full-scale implementation, I will build small standalone prototypes and run targeted integration tests to verify that concurrent/asynchronous database requests prevent double-booking conflicts and that map coordinates render and filter accurately.

---

## 8. Out of Scope (Project Boundaries & Phased Delivery)
To keep the project scope realistic and ensure high execution quality:
- **Stage 1 (MVP Focus):** The initial release focuses strictly on account management, conflict-free offline game booking on the interactive map, match result logging with ELO updates, user profiles, and basic Admin moderation. Tournaments, the `Organizer` role, complex cheating/result dispute workflows, and the bad-weather video call room fallback are deferred to **Stage 2 (Post-MVP)**.
- **No real-time online gameplay or board monitoring:** The platform coordinates matches, logs results, and (in Stage 2) provides a simple audio/video call room fallback; it does not host interactive digital board games or monitor physical board states. If neither player records the moves after a match, the system will simply mark the moves as not saved rather than attempting to reconstruct them.
- **No built-in AI features:** AI move analysis, automated cheat detection, and AI matchmaking assistants will not be included.

