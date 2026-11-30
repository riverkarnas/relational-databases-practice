# Celestial Bodies Database

A PostgreSQL database named `universe` that stores galaxies, constellations, stars, planets and moons. Certification project for freeCodeCamp's Relational Databases Certification.

## Schema

| Table | Description | Links to |
|-------|-------------|----------|
| `galaxy` | Galaxies | none |
| `constellation` | Constellations | `galaxy_id` references `galaxy` (required) |
| `star` | Stars | `galaxy_id` references `galaxy` (required) |
| `planet` | Planets | `star_id` references `star` (optional) |
| `moon` | Moons | `galaxy_id` references `galaxy` (required), `planet_id` references `planet` (optional) |

Relationships, written as (min,max):

- A galaxy has (0,n) constellations, stars and moons. Each of those belongs to exactly one galaxy (1,1).
- A star has (0,n) planets. A planet has (0,1) star.
- A planet has (0,n) moons. A moon has (0,1) planet.

## Requirements

- PostgreSQL 18 installed, with `psql` working in your terminal
- The `universe.sql` file from this repository

## Setup

1. Create the `freecodecamp` role. Enter your `postgres` password when asked.

   ```bash
   psql -U postgres -c "CREATE ROLE freecodecamp WITH LOGIN SUPERUSER PASSWORD 'freecodecamp';"
   ```

2. Load `universe.sql`, from the folder that contains the file. Enter your `postgres` password when asked.

   ```bash
   psql -U postgres -f universe.sql
   ```

3. Connect to the database. The password is `freecodecamp`.

   ```bash
   psql --username=freecodecamp --dbname=universe
   ```

## Navigation

Once connected, useful commands are:

| Command | What it does |
|---------|--------------|
| `\dt` | List tables |
| `\d planet` | Show the structure of the `planet` table |
| `\l` | List databases |
| `\q` | Quit |

## Delete and Reload

To delete the database and load it again:

```bash
psql -U postgres -c "DROP DATABASE universe;"
psql -U postgres -f universe.sql
```