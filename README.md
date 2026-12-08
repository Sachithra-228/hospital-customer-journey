# Hospital Customer Journey

An interactive, single-page map of a hospital customer journey: six stages from the entrance to the ward or exit, with every department and the roles inside it.

## What you can do

The whole app fits one screen: the page itself never scrolls.

- **Loading screen**: a short heartbeat-line animation while the page gets ready.
- **Walk the journey**: click a numbered stage (or use the left/right arrow keys). Under the stage line is a picture of that stage (car park, reception, consultation room, lab, pharmacy, ward), then its departments as tiles with icons; tap a tile to see its roles. On phones the roles open in a bottom sheet.
- **Search**: type a role or department (for example "nurse", "cashier", "lab"). Matching stages light up with a count, and each result jumps straight to its department.
- **Full map**: all six stages on one screen, departments closed. Click a department and its roles open in a panel on the right, with Previous / Next to move through every department. Click a stage heading to walk that stage.
- **About**: the "i" button holds the board's description and the totals.
- **Shareable links**: `#stage-1` … `#stage-6` and `#map` open a specific view.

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
