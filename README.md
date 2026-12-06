# School Fixture Repair Guide

A searchable web page for repairing and replacing restroom fixtures (toilets, urinals, sinks, faucets, showers, fountains) in NYC public schools.

## Files

- `index.html`: the whole app
- `schools.json`: school buildings and student bathroom counts, from NYC Open Data (Local Law 60, 2016-17)
- `models.json`: certified commercial fixture models, from the U.S. Department of Energy Compliance Certification Database

## Run it

The page loads the two JSON files, so it needs to be served by a web server (GitHub Pages works). Opening `index.html` straight from disk won't load the data.

## Limits outside Claude

The shared parts stock list and stock photos use storage provided by claude.ai, so they don't work on other hosts. Repair guides, parts, schools and models work anywhere. Favorite schools are saved in the browser.
