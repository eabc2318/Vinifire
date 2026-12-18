# Vinyfire

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat&logo=python&logoColor=white)
![CLI](https://img.shields.io/badge/Interface-CLI-4EAA25?style=flat&logo=gnubash&logoColor=white)
![Ruff](https://img.shields.io/badge/Linter-Ruff-D7FF64?style=flat&logo=ruff&logoColor=black)
![pytest](https://img.shields.io/badge/Tests-pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Development-orange?style=flat)

**Vinyfire** is a Python command-line interface (CLI) application for searching and downloading music (songs, albums, artists) directly from the terminal.

## Planned Features (MVP)

- **Music Search**: look up songs, albums, and artists from the CLI.
- **Downloader**: automated downloads via API to the configured directory.
- **JSON Configuration**: customizable download directory path, file format, and theme.

## Documentation

- [Design & Architecture](docs/conception.md)
- [CI/CD Pipeline](docs/ci-cd.md)
- [Dependencies & Tooling](docs/dependencies.md)

## Project Structure

```text
vinyfire/
├── .github/
│   └── workflows/
│       ├── cd.yml
│       ├── ci.yml
│       ├── dev.yml
│       ├── main.yml
│       └── pr.yml
├── docs/
│   └── conception.md
├── src/
│   └── vinyfire/
│       └── .gitkeep
├── tests/
│   └── .gitkeep
├── .gitignore
├── README.md
└── pyproject.toml
```
