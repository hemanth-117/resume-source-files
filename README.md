# Resume CI/CD Pipeline

Automated workflow that triggers whenever changes are merged into `master`, compiles [`resume_source.tex`](./resume_source.tex) into a PDF, and updates the latest PDF in **GitHub Releases**. 

> **Note:** Generated PDFs are ignored by [`.gitignore`](./.gitignore) and are **never** committed to the Git repository.

---

## 🔗 Live Download Link

Every time you merge into `master`, GitHub Actions compiles the TeX source and attaches `resume.pdf` to the `latest` Release:

- **Direct Download Link (Latest PDF):**  
  [https://github.com/hemanth-117/resume-source-files/releases/latest/download/resume.pdf](https://github.com/hemanth-117/resume-source-files/releases/latest/download/resume.pdf)

- **Release Page:**  
  [https://github.com/hemanth-117/resume-source-files/releases/tag/latest](https://github.com/hemanth-117/resume-source-files/releases/tag/latest)

---

## 📋 Requirements & Permissions

### 1. GitHub Repository Permission (Mandatory)
GitHub Actions requires write permissions to create/update releases:
1. Go to repository settings: [Settings → Actions → General](https://github.com/hemanth-117/resume-source-files/settings/actions)
2. Under **Workflow permissions**, select **"Read and write permissions"**.
3. Click **Save**.

### 2. Workflow File Permissions
The workflow requests write scope to publish the release:
```yaml
permissions:
  contents: write
```

---

## 💻 Running Locally

If you want to compile `resume_source.tex` on your local Mac:

- **Option A (Tectonic - Recommended, lightweight):**
  ```bash
  brew install tectonic
  tectonic resume_source.tex
  ```

- **Option B (Docker - Uses exact GitHub Actions environment):**
  1. Open the **Docker** application.
  2. Run:
     ```bash
     docker run --rm -v "$PWD":/workdir -w /workdir ghcr.io/xu-cheng/latex-docker pdflatex resume_source.tex
     ```
