# UOVIOW

A personal learning site: notes on modern proxy technologies, network protocols, routing and data privacy, plus guides for setting up a VPS.

**Website:** <https://raf-legiz.github.io/UOVIOW-RAF-DOCS/>

> This is a personal, non-commercial project. It offers no public access to any service, no ready-made configurations and no instructions for reaching blocked resources.

## What the site covers

- **Home page**: project goals, how the setup works, security notes and a FAQ.
- **VPS guides**: connecting, SSH, securing the connection, swap file, two-factor authentication for SSH, Fail2ban, UFW and update checks.
- **Legal pages**: usage rules, terms of service and privacy policy.

## Built with

- [Zensical](https://zensical.org): a static site generator for documentation.
- Markdown with extensions: admonitions, content tabs, Mermaid diagrams and code annotations.
- GitHub Actions and GitHub Pages: automatic build and deployment.

## Repository structure

```text
.
├── .github/workflows/docs.yml   # build and deploy workflow
├── docs/
│   ├── index.md                 # home page
│   ├── rules.md                 # usage rules
│   ├── terms.md                 # terms of service
│   ├── privacy.md               # privacy policy
│   ├── VPS/                     # VPS setup guides
│   ├── assets/                  # logo and images
│   ├── javascripts/extra.js
│   └── stylesheets/extra.css
├── zensical.toml                # site configuration
└── requirements.txt             # Python dependencies
```

## Running locally

Requires Python 3.

```bash
git clone https://github.com/raf-legiz/UOVIOW-RAF-DOCS.git
cd UOVIOW-RAF-DOCS

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

zensical serve                   # live preview on a local address
zensical build --clean           # build into the site/ folder
```

## Deployment

The site is built and published automatically on every push to the `main` branch using GitHub Actions. In the repository settings (**Settings → Pages**), the source is set to **GitHub Actions**.

## Content guidelines

- Never publish real keys, domains, IP addresses, ports or tags.
- Describe technologies and possible mechanisms, not the current server configuration.
- Write commit messages as `type: short description` (`docs:`, `ci:`, `chore:`, etc.).

## Contact

Questions and suggestions: open an issue in this repository.