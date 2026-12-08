# Hospital Customer Journey

An interactive, single-page map of a hospital customer journey: six stages from the entrance to the ward or exit, with every department and the roles inside it.

## What you can do

The app fills one screen: the page itself never scrolls (the full map scrolls inside its own area).

- **Loading screen**: a short heartbeat-line animation while the page gets ready.
- **Walk the journey**: click a numbered stage (or use the left/right arrow keys). Under the stage line is a picture of that stage (car park, reception, consultation room, lab, pharmacy, ward), then its departments as tiles with icons; tap a tile to see its roles. On phones the roles open in a bottom sheet.
- **Search**: type a role or department (for example "nurse", "cashier", "lab"). Matching stages light up with a count, and each result jumps straight to its department.
- **Full map**: a swimlane diagram. The six stages are the columns and every department has its own lane, with its roles shown in a box under its stage (departments with no sub-roles on the board show just their name). A thin line separates each department; there are no column lines or arrows, nothing needs a click, and the text stays full size: the map scrolls down inside its own area (never sideways), with the stage headings pinned at the top. On screens narrower than 1200px it becomes stage cards, each listing its departments and their roles. Click a stage heading to walk that stage.
- **Journey map**: a mind map that branches left to right: Customer Journey → stages → departments → roles (for example Entrance → Car Park → Security officer). Everything is open from the start. Click any node, or its round badge, to collapse it (the badge shows `+N` hidden items) or open it again. Use **Expand all** / **Collapse all**, drag to move around, use `−` / `+` (or Ctrl + scroll) to zoom, and **Fit** to see the whole map. Search highlights matching nodes.
- **About**: the "i" button holds the board's description and the totals.
- **Shareable links**: `#stage-1` … `#stage-6`, `#map` and `#journey` open a specific view.

## The six stages

| # | Stage | Departments |
|---|-------|-------------|
| 1 | Entrance | Car Park |
| 2 | Inquiry and Appointment | Front Office, Call Centre |
| 3 | Visit | OPD Nursing, OPD Doctors, ETU Nursing, ETU Doctors, Channelling Assistants, Channelling Doctors, Dental, Optometric, Physiotherapy |
| 4 | Tests | Phlebotomy, Laboratory, Radiology |
| 5 | Meds | Pharmacy |
| 6 | Ward / Exit | Patient Registration Unit, In-Patient Care / Ward |

Colours: a white page with the teal, sky blue and green hospital palette. All roles use one light green.

## Run it

It is one self-contained `index.html` with no build step and no dependencies. Open it in a browser, or publish it with **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root).

## Source

Built from the "Customer Journey" whiteboard. The original board was not changed.
