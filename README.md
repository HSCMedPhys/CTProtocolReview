# CT Protocol Review

A single-file, browser-based tool for reviewing and standardizing CT protocols across all of a fleet's scanners, branded for The University of New Mexico.

## Use

Open `index.html` in a browser (Chrome, Edge, Safari or Firefox). No install or server is needed. All parsing happens locally, and nothing is uploaded.

1. **Scanners:** add each scanner with its vendor, model and specs.
2. **Import:** load protocol exports (PDF, CSV, HTML or text) and assign each file to a scanner.
3. **Protocols:** review the parsed values and assign protocols to groups of like exams.
4. **Groups & report:** compare each group across scanners, with differences highlighted, and write recommendations.

## Sections and sign-off

Each protocol group belongs to one or more sections: Pediatrics, Body, Neuro, Chest and MSK. The app guesses a group's section from its name, and you can tick or untick sections next to the group's name to change it.

Each section prints as its own PDF. The PDF ends with a sign-off page that has:
- a summary of the section's protocols
- the recommended changes
- signature lines for the section radiologist, the physicist and the CT modality supervisor

## Data

Work autosaves in the browser's local storage. Use **Save project** to keep a JSON copy, and **Open project** to load one.

## Notes

- The kernel-family map, the iterative-reconstruction strength bands and the scanner spec library are starter values. Check them against your own phantom data.
- The files in `samples/` are mock export formats used for testing.
