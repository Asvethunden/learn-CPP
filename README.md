# C++ Mastery Lab
Static learning website. Open index.html or serve with `python -m http.server 8000`.
## GitHub Pages
1. Create a public GitHub repository.
2. Extract the ZIP and upload the contents (index.html must be at repository root).
3. Settings > Pages > Deploy from a branch > main > / (root) > Save.
4. Open the published URL when GitHub finishes deploying.
## Content editing
Each data file assigns an array to a window property. Add lessons with unique sequential IDs; challenges reference a topic ID and contain title, tier, prompt, hints, code, tests (stdin/output). Quizzes contain topic, type, question, optional options/code, answer and explain. Projects contain title, description, code and milestones. Dry runs contain title, topic, code (array of lines) and steps. Each step has a one-based line, vars (name/type/value/address), output (complete accumulated text), explain, optional stack (array of frame labels). Addresses are illustrative. Add a step for each meaningful execution event, not each source line; test the actual program independently. Pattern traces are cell snapshots rather than full statement-level execution traces.
## Limitations
This is an initial working edition, not the exhaustive requested curriculum. Each topic has one main example; the challenge and quiz banks are limited, and several advanced trace types are absent. The 502 project is a deck/dealing milestone rather than a complete game. The Piston endpoint may require authorization or reject browser requests; no API key is included. Local progress stays in the browser. Example and pattern outputs were generated using g++ C++17 on Linux; Windows and browser integration have not been tested. Generic code annotations are rule-based, not semantic analysis. The mock exam uses exact text grading and topic/time selection; it does not grade arbitrary code.
