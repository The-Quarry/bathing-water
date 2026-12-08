# Guernsey bathing water

Interactive map of sea water quality at Guernsey's designated bathing beaches, with every sample result since 2023.

Data comes from the States of Guernsey (gov.gg/bwq), archived by Quarry Studio. After each sweep the studio publishes
`bathing-water/latest.json` to Firebase Storage, and this page reads it on load:

https://storage.googleapis.com/editorial-dashboard-44c1b.firebasestorage.app/bathing-water/latest.json

## Testing

- `?data=<url>` loads a different JSON file, for example a local copy.
- `?locate=1` makes the markers draggable and shows a `LOCATIONS` block to paste back into `index.html`.
- `#<slug>` opens a beach, for example `#petit-bot`.

Beach positions live in the `LOCATIONS` constant in `index.html`.
