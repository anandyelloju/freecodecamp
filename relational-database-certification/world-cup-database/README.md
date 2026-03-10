# World Cup Database

PostgreSQL database built for the freeCodeCamp Relational Database Certification.

## Tables
- teams
- games

## Relationships
teams → games

- winner_id → teams.team_id
- opponent_id → teams.team_id

## Run

psql -U freecodecamp < worldcup.sql