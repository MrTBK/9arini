# 9arini

Web-based e-learning platform for Tunisian high-school students, providing courses with exercises and progress tracking across school subjects.

## Structure

- `index.html` and `html/` contain pages for browsing subjects (`matiere.html`), opening courses (`cours.html`), registration (`signin.html`), and login (`login.html`).
- `css/` holds stylesheets (`index.css`, `matiere.css`, `cours.css`, `login.css`, `signin.css`).
- `js/` handles client-side behavior across `index.js`, `matiere.js`, and `cours.js`.
- `php/` implements server-side handlers using PHP PDO (`index.php`, `login.php`, `register.php`, `matiere.php`, `cours.php`).
- `9arini.sql` defines the MySQL schema (`users`, `cours`, `user_cours`).

## Tech stack

Front-end pages use HTML, CSS, and JavaScript. Server handlers use PHP PDO with session authentication backed by MySQL.

## Local setup

1. Create a MySQL database named `9arini` and import `9arini.sql`.
2. Verify database credentials in `php/login.php` (defaults to `localhost`, user `root`, empty password).
3. Serve the repository root with PHP or an Apache stack such as XAMPP or WAMP, then open `index.html`.
