# 40C3 Multistream & Live-Fahrplan

A lightweight web dashboard to watch multiple livestreams of the **40th Chaos Communication Congress (40C3)** simultaneously while keeping track of the current schedule right below each stream.

## Features

* **Multistream Grid:** Watch all main 40C3 halls at the same time on a single page.
* **Focus Mode:** Click on the respective hall button (*Distribute*, *Fork*, *Inspect*, *Modify*) to enlarge the selected stream and move it prominently to the top of the dashboard.
* **Live Schedule (Fahrplan):** Displays the currently running talk as well as the upcoming session (including start time) directly underneath each video.
* **Authentic 40C3 Design:** Styled using the official color palette and original fonts (*Jersey 10* & *Hack*) from the congress website.
* **Responsive Layout:** Automatically adapts to different screen sizes.

## Quick Start & Usage

This project requires zero build tools, frameworks, or backend dependencies.

1. Clone or download the repository:
   ```bash
   git clone https://github.com/maxi436/40c3-multistream
   ```
2. Simply double-click `index.html` to open it in your browser (e.g., Safari, Firefox, or Chrome).

## Project Structure

* `index.html` – Main page containing the video grid and the JavaScript logic for streams and the live schedule.
* `style.css` – Layout, grid system, focus view, and responsive styling.
* `fonts.css` & `fonts/` – Fonts and CSS color variables from the 40C3 design system.

## Credits

* Video streams and schedule data are hosted by the **Chaos Computer Club (CCC / c3voc)**.
* Fonts and color palette are sourced from the official **40C3** website.


### License

The source code of this project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

*Note: Embedded livestreams, schedule data, and visual design assets belong to the Chaos Computer Club (CCC / 40C3). The fonts used (Hack & Jersey 10) are subject to their respective open-source licenses – see [fonts/OFL.txt](fonts/OFL.txt) for details.*
