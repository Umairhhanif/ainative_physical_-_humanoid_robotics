# Quickstart: AI-Native Robotics Docs

This project uses [Docusaurus](https://docusaurus.io/) to build the documentation site.

## Prerequisites

- **Node.js**: version 18.0 or above
- **npm**: version 9.0 or above (usually bundled with Node)

## Setup

1.  **Clone the repository**:
    ```bash
    git clone <repo-url>
    cd ainativerobotics
    ```

2.  **Install dependencies**:
    ```bash
    npm install
    ```

## Development

Start the local development server:

```bash
npm start
```

- The site will open at `http://localhost:3000`.
- Changes to markdown files are reflected instantly.

## Build & Test

To verify the build (CI check):

```bash
npm run build
```

To check for broken links:

```bash
npm run build && npm run docusaurus check
```

## Project Structure

Content is located in the `docs/` directory, organized by section:

- `docs/01-foundations/`
- `docs/02-learning/`
- ...

To add a new page, create a `.md` file in the appropriate folder and add the following frontmatter:

```yaml
---
title: My Page Title
sidebar_position: 1
---
```
