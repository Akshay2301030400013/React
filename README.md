# React Quiz App

A React learning project configured as `quiz-app`, with Bootstrap for user interface components and Create React App for local development and production builds.

**Developer:** [Akshay](https://github.com/Akshay-M-Gupta)

> **Repository status:** The default branch currently contains package configuration and a lockfile. The React source and public assets must be added before the application can be started or built.

## Intended workflow

The package name identifies this as a quiz-app project. The following is the intended experience, to be confirmed once the UI source is added.

```mermaid
flowchart TD
    A["Open quiz"] --> B["View question"]
    B --> C["Select an answer"]
    C --> D{"More questions?"}
    D -->|Yes| B
    D -->|No| E["View result"]
```

## Technology stack

| Area | Technology |
| --- | --- |
| Frontend | JavaScript, React 18, React DOM |
| UI | Bootstrap 5, React Bootstrap |
| Build tooling | Create React App, react-scripts 5 |
| Testing dependencies | React Testing Library, Jest DOM, User Event |
| Performance tooling | Web Vitals |

## Repository structure

| Path | Purpose |
| --- | --- |
| `package.json` | Dependencies, project metadata and npm scripts |
| `package-lock.json` | Locked dependency versions |
| `.gitignore` | Files excluded from Git |
| `src/` (needed) | React components, quiz state and entry point |
| `public/` (needed) | HTML entry document and static assets |

## Local development

After restoring the missing application source, install Node.js and npm, then run:

```bash
git clone https://github.com/Akshay-M-Gupta/React.git
cd React
npm ci
npm start
```

Open [http://localhost:3000](http://localhost:3000).

| Command | Purpose |
| --- | --- |
| `npm start` | Start the development server |
| `npm test` | Run the interactive test runner |
| `npm run build` | Generate production output in `build/` |
| `npm run eject` | Expose the build configuration permanently (optional and irreversible) |

## Deployment

Once the source is complete and the production build succeeds, deploy the generated `build/` folder to a static hosting service.

## References

- [React documentation](https://react.dev/)
- [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started)
- [Deployment guide](https://facebook.github.io/create-react-app/docs/deployment)
- [Troubleshooting](https://facebook.github.io/create-react-app/docs/troubleshooting)

## Author

Akshay Gupta · [GitHub profile](https://github.com/Akshay-M-Gupta)
