# Geometry Mastery

A lightweight, responsive geometry study website for five course sections:
- Properties of inequalities and the Exterior Angle Theorem
- Triangle side/angle inequalities
- Parallel lines
- Geometry theorems
- Parallelograms

## Features
- Short lessons, worked examples, and quick quizzes
- Mastery tracking saved in browser local storage
- Math scratchpad with common geometry symbols
- Built-in topic-aware study helper
- Optional connection to a local Ollama server (default model: `llama3.2`)

## Publish with GitHub Pages
This repository includes a GitHub Actions workflow in `.github/workflows/deploy.yml`.
In the repository, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source if it is not already selected. The workflow will then publish the site after pushes to `main`.

## Local Ollama tutor
Install and run Ollama on your own computer, pull a model such as `llama3.2`, and keep the Ollama service running. Open the site and use **Try local Ollama**. Browser cross-origin access may need to be enabled in your local Ollama configuration. No hosted AI service is used by this site.

## Notes
The lesson material is general topic-based study content. It has not yet been checked against the exact class handouts or answer keys.
