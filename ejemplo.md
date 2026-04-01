# 🚀 Celestial Bodies Database

## 📌 Overview

This project is part of the freeCodeCamp Relational Database Certification. The objective was to build a relational database system using PostgreSQL to store information about celestial bodies. The database is designed to demonstrate proficiency in database structure design, data normalization, and SQL commands such as table creation, data insertion, and relationship management.

## Database Structure

The database, named universe, consists of five interconnected tables representing a hierarchical model of astronomical entities:

1. **galaxy:** Stores information about galaxies.  
2. **star:** Stores information about stars, linked to their host galaxy.  
3. **planet:** Stores information about planets, linked to their host star.  
4. **moon:** Stores information about moons, linked to their host planet.  
5. **constellation:** An additional table to store grouping of stars visible from Earth.

## Entity Relationships

The database follows a strict relational model where child tables reference parent tables via Foreign Keys:

- A **Star** belongs to one **Galaxy** (star.galaxy_id references galaxy.galaxy_id).
- A **Planet** orbits one **Star** (planet.star_id references star.star_id).
- A **Moon** orbits one **Planet** (moon.planet_id references planet.planet_id).
- **Constellation** stands as an independent entity for organizational purposes.

## Design Decisions & Constraints

### Data Types

To fulfill the project requirements and ensure data integrity, the following data types were strategically used:

- **INT:** Used for discrete values such as age_in_millions_of_years and number_of_moons.  
- **NUMERIC:** Used for distance_from_earth and temperature. NUMERIC was preferred over FLOAT to maintain precision for scientific measurements.  
- **TEXT:** Used for description fields to allow for variable-length detailed entries without a fixed character limit.  
- **BOOLEAN:** Used for binary state columns like has_life and is_spherical.  
- **VARCHAR:** Specifically used for the name column in all tables to optimize storage for string-based identifiers.

### Keys and Constraints

- **Primary Keys:** Every table has a primary key named following the convention table_name_id (e.g., galaxy_id, star_id). They are set to SERIAL to auto-increment.  
- **Foreign Keys:** Relationships are enforced with Foreign Keys matching the name of the referenced primary key (e.g., star_id in the planet table).  
- **Uniqueness:** The name column in every table is set to UNIQUE to prevent duplicate entries for the same celestial body.  
- **Non-Null Constraints:** Critical identification columns like name and primary keys are set to NOT NULL to ensure every record is properly identifiable.

## Usage Instructions

### Prerequisites

- PostgreSQL installed.
- Access to the terminal or a SQL client.

### Installation

1. **Create the Database:** Connect to PostgreSQL and create the database.  
psql --username=freecodecamp --dbname=postgres  
CREATE DATABASE universe;  
\c universe  
3. **Run the SQL Script:** You can restore the database structure and data using the provided universe.sql dump file.  
psql -U postgres < universe.sql

## Example Queries

### Find all planets that have life:

`SELECT name FROM planet WHERE has_life = TRUE;`

### Count the number of moons for each planet:
`
SELECT p.name, COUNT(m.moon_id) as moon_count 
FROM planet p 
LEFT JOIN moon m ON p.planet_id = m.planet_id 
GROUP BY p.name;
`

## 👨‍💻 Author
**Jurgen Kings (Jorge Reyes)**  
🌐 [jurgenkings.com](https://jurgenkings.com)  
📧 jorgereyes@jurgenkings.com  

Project developed as part of the Relational Database Curriculum.
