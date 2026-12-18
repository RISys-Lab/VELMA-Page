<div align="center">

<img src="assets/velma.svg" alt="VELMA" width="120">

<h1>VELMA</h1>

<h3>Unlocking Secure Multilingual Multimodal Capabilities for All</h3>

<p>
  <a href="https://risys-lab.github.io/VELMA-Page/"><img src="https://img.shields.io/badge/Project-Page-2E8B57?style=flat-square&logo=googlechrome&logoColor=white" alt="Project: Page"></a>
  <img src="https://img.shields.io/badge/Paper-Coming%20soon-6E7781?style=flat-square" alt="Paper: Coming soon">
  <img src="https://img.shields.io/badge/Models-Coming%20soon-6E7781?style=flat-square" alt="Models: Coming soon">
</p>

<p><img src="assets/divider.svg" alt="" width="100%" height="3"></p>

<p>
  <a href="#-overview">Overview</a> &nbsp;•&nbsp;
  <a href="#-getting-started">Getting&nbsp;Started</a> &nbsp;•&nbsp;
  <a href="#-repository-structure">Repository&nbsp;Structure</a> &nbsp;•&nbsp;
  <a href="#-acknowledgements">Acknowledgements</a>
</p>

<p><img src="assets/divider.svg" alt="" width="100%" height="3"></p>

</div>

## 🔍 Overview

**VELMA** (**V**ision-**E**nabled **L**arge **M**ultilingual Model for **A**ll) extends Apertus-8B-Instruct-2509 with visual understanding.

This repository contains the source code for the [VELMA project page](https://risys-lab.github.io/VELMA-Page/), which presents the paper's core contributions, modular model architecture, benchmark evaluations, and interactive qualitative case studies.

## 🚀 Getting Started

### Local Development

Since the page uses a Tailwind CSS CDN and is written in vanilla HTML/JavaScript, it can be run locally without any compilation. To avoid CORS issues when loading image assets, it is recommended to run the page using a lightweight local web server.

#### Option 1: Python (Built-in)
If you have Python installed, run this command in your terminal:
```bash
python3 -m http.server 8000
```
Then open your browser and navigate to: [http://localhost:8000](http://localhost:8000)

#### Option 2: Node.js / npm
If you prefer Node.js, you can use `npx` to spin up a quick server:
```bash
npx serve .
```
Then navigate to the URL provided in the console (usually [http://localhost:3000](http://localhost:3000) or [http://localhost:5000](http://localhost:5000)).

### Hosting on GitHub Pages

<details>
<summary><b>View hosting steps</b></summary>

Follow these steps to host this project page on GitHub:

1. **Create a GitHub Repository**: Create a new public repository on GitHub (e.g., `VELMA-Page`).
2. **Push the Code**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit of VELMA project page"
   git branch -M main
   git remote add origin https://github.com/<username>/VELMA-Page.git
   git push -u origin main
   ```
3. **Enable GitHub Pages**:
   - Go to your repository page on GitHub.
   - Click on **Settings** (gear icon) -> **Pages** in the left sidebar.
   - Under **Build and deployment** -> **Source**, select **Deploy from a branch**.
   - Under **Branch**, select `main` and `/ (root)`, then click **Save**.
4. **View the Site**: Within a few minutes, GitHub Actions will deploy your page. It will be accessible at:  
   `https://<your-username>.github.io/VELMA-Page/`

</details>

## 📁 Repository Structure

```text
├── assets/                  # Images used in qualitative case studies
├── index.html               # Main entrypoint of the project page (HTML, Tailwind CSS, JS)
└── README.md                # Project page documentation (this file)
```

## 🙏 Acknowledgements

- **Computing Resources**: We acknowledge the **EuroHPC Joint Undertaking** for awarding access to the Leonardo supercomputer hosted at **CINECA, Italy**.

---

<p align="center">
  <a href="https://github.com/RISys-Lab"><img src="https://github.com/RISys-Lab.png?size=200" alt="RISys-Lab" width="40"></a><br>
  <sub>Developed at <a href="https://github.com/RISys-Lab"><b>Robust Intelligent Systems Lab (RISys-Lab)</b></a>, Khalifa University</sub>
</p>
