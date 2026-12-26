# july2026

A lightweight, multi-runtime toolkit for **interactive simulations, game logic, browser previews, and agent-ready workflows**—combining Python modules, a Node/JS simulator, a zero-setup HTML interface, automated tests, and a `SKILL.md` specification.

## Why This Project?

Prototyping deterministic logic (like turn-based boards or state machines) usually forces a rewrite when you want three things at once:
1. **Fast local verification** in Python (`pytest` / `unittest`).
2. **Scripted simulations & batch runs** in JavaScript/Node.
3. **Visual inspection & agent integration** via a browser view and `SKILL.md`.

`july2026` keeps those layers side by side so you can iterate on rules, benchmark outcomes, and expose the workflow cleanly.

## Repository Structure

```text
.
├── .github/          # CI workflows, issue/PR templates, automation
├── SKILL.md          # Agent / assistant skill definition & usage contract
├── index.html        # Browser-based UI / interactive preview
├── package.json      # Node scripts & dependencies
├── simulate.js       # Simulation runner & scenario harness
├── tic.py            # Core Python game / state-machine module
├── test_tic.py       # Unit tests for tic.py
└── test.py           # Additional integration / project checks
```

## Quick Start

### 1. Run Python Tests
```bash
python -m unittest discover -s . -p "test*.py"
# or, if using pytest:
pytest
```

### 2. Run JS Simulations
```bash
npm install
node simulate.js
```

### 3. Open the Web Interface
Open `index.html` directly in your browser, or serve it locally:
```bash
npx serve .
# or
python -m http.server 8080
```

## Using `SKILL.md`

`SKILL.md` documents the expected inputs, behaviors, and guardrails so AI coding agents and automation tools can invoke or extend the project's capabilities consistently. Check that file before wiring this repo into an agent harness.

## Contributing & CI

- Check `.github/` for required status checks before opening a pull request.
- Add corresponding tests in `test_tic.py` or `test.py` whenever you change simulation or game rules.
- Keep `SKILL.md` in sync if you add new commands or interfaces.

## License

Add your preferred open-source license (e.g., MIT or Apache-2.0) and update this section.
