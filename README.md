# MLOps | Machine Learning Operations Specialization

This repository contains a reusable project scaffold to organize work for the Coursera
**MLOps / Machine Learning Operations Specialization**.

## Structure

```text
mlops-coursera-specialization/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── course1/
│   ├── course2/
│   └── scratch/
├── src/
│   └── mlops_specialization/
│       ├── data/
│       ├── features/
│       ├── models/
│       ├── training/
│       ├── evaluation/
│       └── utils/
├── configs/
│   ├── course1/
│   └── course2/
├── data/
│   ├── raw/
│   ├── interim/
│   ├── processed/
│   └── external/
├── models/
├── experiments/
├── scripts/
└── tests/
```

### Suggested usage

1. Create and activate a virtual environment in the project root:

   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   # source .venv/bin/activate
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Initialize git:

   ```bash
   git init
   git add .
   git commit -m "Initial scaffold for MLOps Coursera specialization"
   ```

4. Create a remote repository (e.g. GitHub) and push:

   ```bash
   git remote add origin <your-repo-url>
   git branch -M main
   git push -u origin main
   ```

5. Open this folder as a project in your IDE (e.g. PyCharm), mark `src/` as a sources
   root, and start adding code / notebooks as you progress through the specialization.
