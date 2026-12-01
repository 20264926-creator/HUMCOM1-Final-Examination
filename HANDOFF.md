Handoff: "growth" (HUMCOM1 Final Examination)

Live site: https://20264926-creator.github.io/HUMCOM1-Final-Examination/
Hosting: GitHub Pages (static site)

Purpose

A web map app for routes, parking, and road hazards in the Cordillera region (Baguio, Benguet, Mountain Province, Ifugao, Kalinga, Abra, Apayao).

Features
Routing: From/To search with ETA, distance, and turn guidance. Travel modes are car, motorcycle, walking, truck, jeepney, and bus.
Map: Street, satellite, and dark views, with Follow me, My location, and Whole region buttons.
GPS: Live GPS with a heading indicator, plus sample trips for testing (Baguio to La Trinidad, Baguio to Bontoc, Banaue to Tabuk).
Hazards: A report form covering landslides, accidents, fog, road repair, and clear routes, with a passability status. There are also danger-alert and sound toggles.
Other: A 5-step "How to use" tutorial with voice, a "Rides near you" panel, and a "Reset everything" button.
Tech and data
Maps: Esri
Routing: OSRM
Hazard reports and nearby rides are demo data. The footer tells users to confirm with local authorities before traveling.
Known limitations
Hazard reports aren't saved to a shared backend.
Rides are simulated.
The public OSRM service may be slow or rate-limited.
Live GPS needs browser location permission.
Next steps
Add a real backend for hazard reports (e.g., Firebase or Supabase), with timestamps and expiry.
Make routing avoid or flag closed roads.
Replace or remove the demo ride data.
Test on mobile and weak connections, and consider offline support.
Write a README covering setup, data sources, and credits.
Note for the next person

I only saw the page's rendered text, not the code. Check the repo (20264926-creator/HUMCOM1-Final-Examination) to confirm the map library, file structure, and where the demo data lives. Keep the Esri and OSRM attribution in the footer.
