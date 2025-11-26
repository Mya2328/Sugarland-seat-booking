# Sugarland Theaters – Responsive Seat Booking Prototype

This project is a **front-end prototype** for Sugarland Theaters: a responsive seat booking interface that works across **desktop, tablet, and mobile**.  

It focuses on:
- A clear **seat map** with availability, selection, and premium seats
- **Responsive layouts** that adapt to different screen sizes
- A simple **data model** (`seatData`) that could later be wired up to a real back-end

> This is a UI/UX prototype only – it does not connect to a live database or payment system.

---

##  Goals

- Enable users to **view and book seats** comfortably on:
  - Desktop (planning ahead, detailed overview)
  - Tablet (couch usage, home planning)
  - Mobile (on-the-go, last-minute bookings)
- Show how the **UI and controls change** on different devices to improve completion rates.
- Provide a clean **starting point** for developers to hook up real seat inventory and checkout.

---

##  Features

### Seat Map

- 10 rows (A–J) × 12 columns visually rendered as seats.
- A central **aisle** between seats 6 and 7.
- Each seat has:
  - `row` (`A`–`J`)
  - `col` (`1`–`12`)
  - `zone` (`front`, `middle`, `back`)
  - `type` (`regular`, `premium`)
  - `status` (`available`, `occupied`, `disabled`)
  - `selected` (boolean)

Seat states:
- **Available** – can be selected
- **Selected** – highlighted and added to the summary
- **Occupied** – dimmed and non-clickable
- **Disabled** – blocked seats (e.g. maintenance / social distancing)

### Booking Summary

- Live **list of selected seats** (e.g. `E7`, `E8`)
- Shows seat type (Regular/Premium) and zone (Front/Middle/Back).
- Simple pricing model:
  - Regular: £10.00
  - Premium: £14.50
- Subtotals for Regular and Premium, plus a **total price**.

### Smart Actions

- **Best available** button:
  - Tries to pick 2 adjacent **premium** seats in central rows (E, F, D, G).
  - Falls back to first available seats if needed.
- **Clear** buttons:
  - One on the seat map
  - One in the booking summary
  - Both clear the current selection.

---

##  Responsive Behaviour

The layout changes by screen width:

### Desktop (≥ 1024px)

- **Two-column layout**:
  - Left: large seat map
  - Right: booking summary and pricing
- Smaller seats to show the **whole room** at once.
- Extra controls:
  - Seat size slider (simple zoom behaviour)
  - Helper text for zooming

### Tablet (768px – 1023px)

- Still two columns but more compact.
- Seat size increased slightly for touch interactions.
- Same functionality as desktop, just more space-aware.

### Mobile (< 768px)

- Layout **stacks**:
  - Seat map on top
  - Summary below
- Seats are bigge
