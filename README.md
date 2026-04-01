# ⚽ World Cup Database

## 📌 Overview

This project is part of the freeCodeCamp Relational Database Certification. The objective was to create a Bash script that reads data from a CSV file containing World Cup tournament results and inserts it into a PostgreSQL database. Additionally, the project involves writing SQL queries to extract specific statistics and insights from the stored data, demonstrating skills in database scripting, data manipulation, and complex querying.

## Database Structure

The database, named worldcup, consists of two tables designed to normalize the game data:

1. **teams:** Stores unique team names participating in the tournaments.
2. **games:** Stores individual game records, linking winners and opponents to the teams table.

## Entity Relationships

The schema follows a relational design where game entries reference team entries:

- A **Game** has one **Winner** (games.winner_id references teams.team_id).
- A **Game** has one **Opponent** (games.opponent_id references teams.team_id).

## Design Decisions & Constraints

### Data Types

To ensure data integrity and optimize performance, specific data types were selected:

- **SERIAL:** Used for primary keys (team_id, game_id) to allow automatic incrementation.
- **INT:** Used for the year and goal counts (winner_goals, opponent_goals) as these are discrete numerical values.
- **VARCHAR:** Used for text fields like round and team name to store variable-length strings.

### Keys and Constraints

- **Primary Keys:** Unique identifiers for each table (team_id, game_id).
- **Foreign Keys:** Enforces referential integrity between games and teams.
- **Unique Constraint:** The name column in the teams table is set to UNIQUE to prevent duplicate team entries.
- **NOT NULL:** Applied to all columns to ensure complete data records.

### Script Files

The project utilizes Bash scripts to interact with the database:

- **insert_data.sh:** Reads games.csv, parses each line, checks if teams exist in the database (inserting them if they don't), and populates the games table with the correct foreign key references.
- **queries.sh:** Executes a series of SQL commands to output specific statistics, such as total goals, averages, and lists of champions, matching the required output format.

## Usage Instructions

### Prerequisites

- PostgreSQL installed.
- Bash terminal access.

### Installation

1. **Create the Database:** Connect to PostgreSQL and create the database structure using the provided SQL dump or by running the setup commands.  
psql --username=freecodecamp --dbname=postgres  
CREATE DATABASE worldcup;  
\c worldcup
-- Run creation scripts or import dump  
2. **Run the SQL Script:** Ensure the scripts have executable permissions.
chmod +x insert_data.sh queries.sh
./insert_data.sh
./queries.sh

## Example Queries

### Total goals scored by winners:

`SELECT SUM(winner_goals) FROM games;`

### List of champions by year:

`
SELECT year, name FROM games 
JOIN teams ON games.winner_id = teams.team_id 
WHERE round='Final' ORDER BY year;
`

## 👨‍💻 Author
**Jurgen Kings (Jorge Reyes)**  
🌐 [jurgenkings.com](https://jurgenkings.com)  
📧 jorgereyes@jurgenkings.com  

Project developed as part of the Relational Database Curriculum.