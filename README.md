# Simply Rugby

A rugby club website project built with HTML, CSS and JavaScript. This repository contains the frontend pages and their API integration code.

## Repository status

The backend service and database setup are not included in this repository. Pages can be inspected locally, but login, registration and data management require a compatible backend. This is a learning project, not a production service.

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Public club landing page with news and fixtures sections |
| `home.html` | Additional home page |
| `Login.html` | Login form and API integration |
| `Register.html` | Registration form and API integration |
| `forgot-password.html` | Password recovery page |
| `members.html` | Member management interface |
| `fixtures.html` | Match management interface |
| `training.html` | Training schedule interface |
| `my-squad.html` | Squad interface |
| `profile-settings.html` | Profile settings interface |

These are interfaces present in the source, not a claim that all workflows run without the missing backend.

## Technology

- HTML, CSS and JavaScript
- Bootstrap 5.3 via CDN
- Font Awesome and Google Fonts on relevant pages
- Fetch API for requests to a local service

## Preview locally

With Python 3 installed, run these commands:

```bash
git clone https://github.com/sherrellristau-del/Simply-rugby.git
cd Simply-rugby
python3 -m http.server 8080
```

Open http://localhost:8080/index.html. Stop the server with Ctrl+C.

This command serves static files only. It does not start the backend or create a database. Some styling and images require an internet connection.

## Backend dependency

The frontend currently refers to `http://localhost:8000`. For example, login and registration call `/user/login` and `/user/register`; public content uses routes below `/public`. A compatible backend, data and CORS configuration are needed for these requests.

No backend startup command or demo credentials are supplied because they are not available in this repository. Use dummy information when exploring forms.

## Known limitations

- Several links use `login.html` or `register.html`, whereas the committed filenames are `Login.html` and `Register.html`. This can break navigation on a case sensitive server.
- The package.json test command is a placeholder that exits with an error; it is not an automated test suite.
- `index.js` is a placeholder, not an application server.
- Complete end to end functionality has not been verified from this repository alone.

## Development priorities

- Document and add the backend separately when it is ready to share.
- Make page links consistent with exact filenames.
- Add screenshots using fictional data.
- Add repeatable checks for navigation, forms and API error handling.
- Review asset credits and reuse terms before redistribution.

## Learning focus

Requirements analysis, page design, JavaScript interactions and frontend integration with an API. AI tools assisted development; the code and its behaviour should be reviewed and understood when presenting the project.

## Credits and reuse

The pages reference third party libraries, fonts and images, including Bootstrap, Font Awesome, Google Fonts and Unsplash. Their respective terms apply. No project wide code licence has been selected in this repository.
