# Degree & Prerequisite Planner

An interactive, zero-dependency web application for mapping college courses, checking prerequisite eligibility, planning upcoming semesters, and modeling GPA scenarios.

## Features

- **Interactive Prerequisite Graph:** Visualizes courses as nodes and prerequisites as directed edges. Automatically flags courses as *Completed*, *In Progress*, *Unlocked*, or *Locked*, and highlights dependencies on click.
- **Suggest Next Semester:** Recommends unlocked courses up to a chosen credit limit, prioritizing classes that unlock the most downstream courses.
- **GPA & "What-If" Calculator:** Tracks cumulative GPA, major GPA, and per-semester GPA. Includes a live simulator for testing hypothetical grades and a **Target GPA Solver**.
- **Persistence & Import/Export:** Automatically saves your plan in the browser via `localStorage`, with one-click **JSON** and **CSV** export, **JSON** import, and sample data reset.
- **Course Management:** Full add, edit, delete, search, and status filtering across a responsive dark/light dashboard.

## Screenshots

*(Add screenshots of the Prerequisite Graph and GPA Calculator here once uploaded to your repo.)*

## How to Run

No installation, build tools, or backend server required:
1. Download or clone this repository.
2. Open `index.html` in any modern web browser.

## Architecture Notes

- **Single-File Frontend:** Built with vanilla HTML, JavaScript, and Tailwind CSS (via CDN) so it runs anywhere offline or online.
- **Graph Model:** Each course object stores a `prereqs` array representing incoming directed edges. A recursive depth calculation organizes courses left-to-right across SVG columns, and edge highlighting dynamically traces prerequisites and dependent courses.
- **GPA Calculation:** Uses a standard 4.0 scale (`A = 4.0`, `B = 3.0`, `C = 2.0`, `D = 1.0`, `F = 0.0`) with optional overrides for hypothetical "What-If" grades.
- **Storage:** State is persisted under the `degreeflow_courses_v1` key in `localStorage`.

## Future Improvements

- [ ] Add unit tests for prerequisite-checking and GPA math logic
- [ ] Support custom GPA scales (plus/minus grading)
- [ ] Add drag-and-drop semester scheduling
