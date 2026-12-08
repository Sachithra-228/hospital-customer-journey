# Hospital Customer Journey

An interactive, single-page map of a hospital customer journey: six stages from the entrance to the ward or exit, with every department and the roles inside it.

## What you can do

The whole app fits one screen: the page itself never scrolls.

- **Loading screen**: a short heartbeat-line animation while the page gets ready.
- **Walk the journey**: click a numbered stage (or use the left/right arrow keys). Each stage has its own illustration (car park, reception, consultation room, lab, pharmacy, ward) and its departments as tiles with icons; tap a tile to see its roles. On phones the roles open in a bottom sheet.
- **Search**: type a role or department (for example "nurse", "cashier", "lab"). Matching stages light up with a count, and each result jumps straight to its department.
- **Full map**: all six stages side by side with their pictures, departments closed. Click a department and its roles open in a panel on the right, with Previous / Next to move through every department.
- **About**: the "i" button holds the board's description, the totals and the colour key.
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

Colours: the page uses a teal, sky blue and green hospital palette. The role colours are kept from the board: mint and lavender = sub-roles (alternating to separate teams), peach = services (Kitchen, Laundry, Housekeeping).

## Run it

It is one self-contained `index.html` with no build step and no dependencies. Open it in a browser, or publish it with **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root).

## Source

Built from the "Customer Journey" whiteboard. The original board was not changed.
