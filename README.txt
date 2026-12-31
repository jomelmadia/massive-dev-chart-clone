FILM DEVELOPMENT CHART SEARCH

Contents
- index.html: the searchable website
- massive_dev_chart.csv: the development chart dataset

Run locally
1. Extract this ZIP file.
2. Open a terminal in the extracted folder.
3. Run:
      python3 -m http.server 8000
4. Open this address in your browser:
      http://localhost:8000

The page reads massive_dev_chart.csv from the same folder. Use a local web server
rather than opening index.html directly, because browsers generally block CSV
fetch requests from file:// pages.

Features
- Full-text search across film, developer, dilution, ISO, format times and temperature
- Dropdown filters for film, developer, ASA/ISO, dilution and temperature
- Results table with 35mm, 120 and sheet times
- Show-more pagination
- Export currently filtered results as CSV

The website uses the CSV supplied in the conversation and does not contact an
external service. Development times are shown as recorded in the CSV.
