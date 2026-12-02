# SimLog

SimLog is the first **FULLY FREE** native Android logbook for flight simulation. Add flights by hand, review recent activity and aircraft totals, and search or edit your logbook offline. Your flights and preferences are stored on your device.

## Settings

Open **Menu → Settings** to choose Light, Dark or Follow device. Motion controls the radar and transitions. The default simulator fills in new entries for you.

In **Settings → Display**, choose ICAO or IATA airport codes and a date format. Airports without an IATA code display their ICAO code. In **Settings → Flight logging**, use **Add network** to add a choice alongside VATSIM, IVAO, Offline, and Other.

Choose a simulator from the flight editor or use **Other simulator…** to save one for future flights. Search the aircraft list by name or ICAO code. You can also add either kind of entry under **Settings → Flight logging**. The aircraft list is included with the app for offline use. [FAA Aircraft Type Designators](https://www.faa.gov/regulations_policies/orders_notices/index.cfm/go/document.current/documentNumber/7360.1)

In **Departure** and **Arrival**, type an ICAO code, IATA code, aerodrome name, or city. Tap a suggestion to fill the airport code in your preferred format. Suggestions work offline, and you can still type a simulator-specific code manually. [OurAirports data](https://ourairports.com/data/)

Flight distances and **Totals** are in nautical miles. Leave distance blank to use the direct distance between known airports, or enter the distance you flew.

Use the **Filters** icon in the Logbook search bar or beside **Time by aircraft** on Totals to see count, flight time, and distance for a date range, aircraft, simulator, or network. Both tabs use the same filters. In flight details, **Fly this route again** starts a new draft with today’s date and copies the airports, aircraft, simulator, network, and optional route. Duration and distance start blank.

## SimBrief

Generate a flight plan in SimBrief. In **Menu → Settings → SimBrief Pilot ID**, enter the numeric ID from your SimBrief account settings. **Import from SimBrief** opens a draft with the airports, aircraft, flight number, planned block time, and optional **Route** field. It uses the planned route distance when available. Known aircraft match the picker, and new aircraft are added to it. Review the date, time, and distance before saving. SimLog sends your Pilot ID to SimBrief only when you request an import. [Navigraph’s SimBrief API documentation](https://developers.navigraph.com/docs/simbrief/fetching-ofp-data)

Open the **Briefing** tab and import a SimBrief plan. Tap an airport’s NOTAMs button to look it up immediately, or load current METARs and TAFs for both airports. **Load weather** sends the ICAO codes to the NOAA/NWS Aviation Weather Center. Import from Logbook to open a draft for logging. [Aviation Weather Center Data API](https://aviationweather.gov/data/api/)

The **Route map** shows airports, fixes, and airway names from the imported plan. Dashed lines mark direct legs. Drag to pan, pinch to zoom, or tap a marker or leg to inspect it. **Fit route** restores the overview. If the map only shows airports, enable **Detailed Navlog** in SimBrief and re-import the plan. The offline Natural Earth basemap shows more detailed coastlines, country borders, and lakes at regional zoom. [Natural Earth data terms](https://www.naturalearthdata.com/about/terms-of-use/)

## Airport NOTAMs

Open the **NOTAMs** tab and select an airport or enter its ICAO code. The lookup is free and sends the airport code to NOTAMET when you tap Search. Tap a notice for the full text supplied by the feed and its UTC validity times. Results carry the NOTAMET attribution and upstream feed. **Settings → Data sources & licences** links to the licence and terms. Coverage depends on the source. This feature is for flight simulation. [NOTAMET API](https://notamet.com/api) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Flight backups

Use **Menu → Back up flights** to save your entire logbook as a JSON file. On the other device, open **Menu → Restore flights** and choose that file. Restore adds flights that are missing and keeps your current copy of each flight already in the logbook. Backups contain flights, including notes. App settings stay on the device.

Use **Menu → Export flights as CSV** to create a spreadsheet copy of the logbook. Keep the JSON file for restoring flights.

## Privacy

SimLog stores flights and settings on your device. It has no SimLog account, analytics, or advertising. SimBrief receives your saved Pilot ID when you request an import. NOTAMET and NOAA/NWS receive your selected airport codes when you request NOTAMs or weather. The services receive your IP address when your device connects. Android’s document picker saves backups and CSV exports with flight details and notes to the location you select.

SimLog contacts GitHub Releases to check for app updates when you open the app or tap **Settings → Check for updates**. GitHub receives your IP address. When an update is available, **Download** opens the APK link in your browser. Android asks you to confirm installation.
