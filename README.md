# Admission Tracker

A Bangladesh university admission tracker with live deadline countdowns, exam dates, fees, seats and a personal application checklist saved on your device.

Live demo: https://nafiz-xd.github.io/admission-tracker/

## Features

- University cards for 8 institutions across types: University of Dhaka, BUET, Dhaka Medical College, Jahangirnagar University, North South University, BRAC University, University of Rajshahi and University of Chittagong
- Each card shows a real campus photo header, application deadline, admission test date, application fee in ৳, approximate seats and a link to the official website
- Live countdown chip on every card, computed in JavaScript from the application deadline and refreshed every minute (shows "Applications closed" after the deadline)
- Filter by type: All / Public / Private / Engineering / Medical
- Personal checklist per university — Applied ✓ / Admit card ✓ / Exam done — persisted in `localStorage`, with an overall progress bar
- Crimson/maroon academic design with a vertical timeline layout, gold accents and scroll-reveal card animations
- Fully responsive, no build step, no accounts or API keys — works from `file://` and on GitHub Pages

> Dates, fees and seat counts are guide figures for the 2026–27 session for planning — always confirm the final circular on the university's official website.

## Campus Photo Credits (Wikimedia Commons)

All photos are from Wikimedia Commons (`upload.wikimedia.org`) and remain under their original licences:

- `images/du.jpg` — "Greek Memorial – TSC Complex – University of Dhaka Campus – Dhaka 2015-05-31 2417.JPG", Wikimedia Commons
- `images/buet.jpg` — "West Palashy Campus, BUET.jpg", Wikimedia Commons
- `images/dmc.jpg` — "DMC1.jpg" (Dhaka Medical College), Wikimedia Commons
- `images/ju.jpg` — "Jahangirnagar University.jpg", Wikimedia Commons
- `images/nsu.jpg` — "North south university campus.jpg", Wikimedia Commons
- `images/brac.jpg` — "Brac University Badda Campus, Rooftop Playground.jpg", Wikimedia Commons
- `images/ru.jpg` — "Rajshahi University Campus 3.jpg", Wikimedia Commons
- `images/cu.jpg` — "Campus, University of Chittagong 1.jpg", Wikimedia Commons

## Tech Used

- HTML5
- CSS3 (vertical timeline, sticky filter pills, keyframe countdown pulse, IntersectionObserver scroll reveal)
- Vanilla JavaScript (live countdowns, type filtering, localStorage checklist)
- Google Fonts: Fraunces, Inter

Built by Nafiz Bin Azad
