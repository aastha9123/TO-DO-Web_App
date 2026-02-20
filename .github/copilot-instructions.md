# Copilot Instructions for "To do App"

Purpose: Short, actionable guidance so an AI coding agent can be immediately productive in this repository.

1. Project overview:
   - Single-file Flask app: main app is `app.py` at repository root.
   - Templates: Jinja templates live in the `templates/` directory (currently `templates/index.html`).
   - No database or external services are present in the repository.

2. How to run (developer workflow):
   - Activate the virtual environment (PowerShell):
     - `.\venv\Scripts\Activate`
   - Run the app: `python app.py` — application runs with `debug=True` (auto-reload enabled).
   - Dependency: `Flask` is used. If a `requirements.txt` is added, install with `pip install -r requirements.txt`.

3. Key patterns and examples to reference:
   - Route definition: `app.py` uses decorator routes. Example from repo:
     - `@app.route("/")` and `@app.route("/home")` both call `home()` which returns `render_template('index.html')`.
   - Adding a new page:
     - Create `templates/<name>.html` and add a route in `app.py`:
       ```py
       @app.route('/tasks')
       def tasks():
           return render_template('tasks.html')
       ```
   - Static files: there is no `static/` folder yet. Follow Flask convention and add `static/` at repo root for CSS/JS/assets.

4. Conventions / constraints discovered in this codebase:
   - Minimal, single-module Flask structure — avoid introducing complex app factories or blueprints unless converting the app to a package.
   - Keep templates in `templates/` and reference them with `render_template()`.
   - Debug mode is enabled in `app.run(debug=True)`; be careful when preparing production-ready changes.

5. What NOT to assume:
   - There is no requirements file, no test harness, and no CI config present — do not modify CI settings or add pipeline assumptions.
   - No database configuration or secrets are present; do not add secrets into repository files.

6. Suggested next actions for agents (actionable):
   - If adding dependencies, also add a `requirements.txt` via `pip freeze > requirements.txt` and list Flask.
   - If adding static assets, create `static/` and reference them in templates with `url_for('static', filename='...')`.
   - Keep changes minimal and local to `app.py` and `templates/` unless the user requests a larger refactor.

7. Helpful file references:
   - `app.py` — primary application entrypoint and route definitions.
   - `templates/index.html` — current frontend template.

If anything in this doc is unclear or you want more detail (tests, packaging, or deploying), tell me which area to expand. 
