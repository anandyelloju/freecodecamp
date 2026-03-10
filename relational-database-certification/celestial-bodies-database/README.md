# Celestial Bodies Database

PostgreSQL database built for the freeCodeCamp Relational Database Certification.

## Tables
- galaxy
- star
- planet
- moon
- asteroid

## Relationships
galaxy -> star,
star -> planet,
planet -> moon

## Run

psql -U freecodecamp < universe.sql