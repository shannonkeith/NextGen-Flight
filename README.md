# NextGen Flight

**Building tomorrow's pilots, technicians, and field engineers today.**

NextGen Flight is a student-engineered youth aviation program based in Detroit. Students assemble, wire, calibrate, and transport a full-motion flight simulator running Microsoft Flight Simulator 2024, then show it off at schools, open houses, and innovation hubs across Michigan. The goal is to connect STEM classrooms with real aviation and technical jobs.

The program runs with the **Boys & Girls Clubs of Greater Detroit** at **Michigan Central**. **UTI (Universal Technical Institute)** and **Delta Air Lines / Delta TechOps** are prospective sponsors and mentor partners.

This repository holds the program's public web pages.

## Pages

| File | What it is |
|---|---|
| [`index.html`](index.html) | Main showcase site: the STEM curriculum modules, the Michigan Showcase Tour, sponsorship tiers with an interactive budget explorer, and the mobile "pit crew" logistics plan. |
| [`budget.html`](budget.html) | **NextGen Flight 313 program budget.** This is a draft planning estimate for a 12-week Boys & Girls Club pilot cohort. It covers first-year cost by program size, what the money buys, the timeline from approval to showcase, and planning assumptions. |
| [`program-brief.md`](program-brief.md) | Program brief: goals, the flight and driving tracks, the 8–10 week cohort outline, and the Detroit Auto Show Industry Day display plan. |
| [`project.html`](project.html) | An earlier copy of the budget page. It has the same content and a heading typo ("NetGen"). It can probably be removed. |

## Program at a glance

### Curriculum modules
1. **Kinematics & Mechatronics**: DOF Reality motion platform integration and motor telemetry
2. **Systems & Computer Science**: MSFS 2024 optimization, GPU tuning, and peripheral mapping
3. **Aviation Physics & Math**: aerodynamics, crosswind vectors, weight and fuel burn
4. **Mobile "Pit Crew" Logistics**: ATA road cases, quick-disconnect harnesses, and timed checklists

### Michigan Showcase Tour
- Davis Aerospace High School (Detroit)
- Michigan Central (Corktown)
- The Detroit Auto Show (Downtown)
- Summer festivals and open houses (statewide)

### 12-week Club pilot cohort
| Phase | Focus |
|---|---|
| Month 1 | Agreements with partners, site walk-through, insurance review |
| Months 1–2 | Order the kit and computer (4–8 week lead time), electrical work, instructor onboarding, recruitment |
| Weeks 1–3 | Shop safety, tools, how motion platforms and flight controls work |
| Weeks 4–8 | Build the frame, actuators, wiring, controller, and seat, with UTI/Delta mentors |
| Weeks 9–11 | Motion calibration, then flight and driving practice |
| Week 12 | Public showcase for families, partners, and sponsors |

The plan assumes a cohort of 12–15 members aged 12–18, meeting for two 2½-hour sessions a week. One shared cockpit switches between flight and driving controls. The simulator needs about 12 × 12 ft of floor space on a dedicated 20-amp, 120-volt circuit.

### Budget summary (draft, December 2026)
- **Pilot cohort, all in:** about **$12,000–$23,000** before partner contributions
- **Year two and later:** about **$5,000–$9,000 per cohort**, since the equipment is reused
- **Sponsor rig tiers (from `index.html`):** Core Simulation Rig about $5,000, Full-Motion Upgrade about $4,500, Tour-Ready Package about $2,000, for about **$11,500** total (planning range **$10,000–$13,000 per rig**). A commercial turnkey simulator costs $15,000–$22,000 or more.

> All figures are estimates, not quotes. They will firm up after vendor quotes and sponsor meetings.

## Media
- Program overview video: https://youtu.be/ptwo80zhIW8

## Viewing the pages
These are standalone static HTML files with no build step. Open any of them in a browser. `index.html` loads Tailwind CSS and Google Fonts from a CDN, so it needs an internet connection to display correctly.

To serve the pages locally:
```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Contact
Prepared by **Shannon Tucker**, NextGen Flight.
