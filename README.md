# DevOps Zero to Hero with Ankush 🚀

A hands-on learning repository covering DevOps, Cloud Computing, Automation, Programming, Containers, Kubernetes and modern infrastructure technologies.

This repository is my personal learning journey, practical command reference and knowledge base. It will grow topic by topic with practical examples, Jupyter Notebooks, commands, explanations and real-world scenarios.

## 🎯 Learning Objectives

- Build strong foundations in Linux, Networking and Programming.
- Learn Git, GitHub and version control workflows.
- Understand containerization using Docker.
- Master Kubernetes and Helm.
- Learn Infrastructure as Code using Terraform.
- Explore AWS Cloud and its core services.
- Understand CI/CD, DevSecOps and GitOps.
- Learn Monitoring, Logging and Observability.
- Learn Python scripting and automation.
- Explore AI-driven DevOps and automation.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming and automation |
| UV | Python project and package management |
| Jupyter Notebook | Interactive learning and documentation |
| IPyKernel | Connects Python environment to Jupyter |
| Git | Version control |
| GitHub | Source code hosting |
| VS Code | Development environment |
| PowerShell | Windows terminal and scripting |

## 📁 Project Structure

```text
Devops-Zero-to-Hero-with-Ankush/
│
├── .venv/                       # Python virtual environment
├── src/                         # Python source code
│
├── .python-version              # Python version configuration
├── pyproject.toml               # Project metadata and configuration
├── requirements.txt             # Python package dependencies
├── uv.lock                      # UV dependency lockfile
├── README.md                    # Project documentation
└── .gitignore                   # Files excluded from Git
```

Technology-specific folders and Jupyter Notebooks will be added gradually.

## 🚀 Initial Project Setup

The following steps document the initial project setup on Windows using PowerShell.

### 1. Create the project directory

```powershell
cd D:\Github_Projects

mkdir Devops-Zero-to-Hero-with-Ankush

cd Devops-Zero-to-Hero-with-Ankush
```

### 2. Initialize Git

```powershell
git init
```

Set the default branch to main:

```powershell
git branch -M main
```

Configure the default branch name for future repositories:

```powershell
git config --global init.defaultBranch main
```

### 3. Initialize the Python project using UV

```powershell
uv init
```

This initializes the Python project and creates the `pyproject.toml` configuration file.

### 4. Create a virtual environment

```powershell
uv venv --seed
```

This creates the `.venv` directory with the selected Python interpreter and seed packages.

### 5. Create requirements.txt

Create a dependency file:

```powershell
New-Item requirements.txt -ItemType File
```

Add the required Python packages to `requirements.txt`.

Example:

```text
ipykernel
jupyter
pandas
numpy
matplotlib
requests
seaborn
pytest
```

These are example dependencies. Add packages based on actual project requirements.

### 6. Install packages using UV

Install all dependencies listed in `requirements.txt`:

```powershell
uv pip install -r requirements.txt
```

Whenever you add or update packages in `requirements.txt`, execute the command again to synchronize the installed packages with the file.

**Important:** Ensure that UV installs packages into the project's `.venv`, not another activated virtual environment.

Check the selected environment:

```powershell
uv run python -c "import sys; print(sys.executable)"
```

If necessary, explicitly target the project environment:

```powershell
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
```

### 7. Configure Jupyter Notebook kernel

Install `ipykernel` through `requirements.txt` and run:

```powershell
uv run python -m ipykernel install --user --name devops-learning --display-name "Python (DevOps Learning)"
```

This registers the project's Python environment as a Jupyter kernel.

Open the project in VS Code:

```powershell
code .
```

Open a `.ipynb` file and select **Python (DevOps Learning)** as the notebook kernel.

### 8. Verify Python environment

Check Python version:

```powershell
uv run python --version
```

Check Python interpreter:

```powershell
uv run python -c "import sys; print(sys.executable)"
```

Expected interpreter:

```text
D:\Github_Projects\Devops-Zero-to-Hero-with-Ankush\.venv\Scripts\python.exe
```

## 📦 Dependency Management

This project currently uses `requirements.txt` to maintain Python package dependencies.

| File | Purpose |
|---|---|
| `requirements.txt` | Lists required Python packages |
| `pyproject.toml` | Stores project metadata and UV project configuration |
| `uv.lock` | Locks dependencies resolved through UV's project dependency management |

### Common dependency commands

Install dependencies:

```powershell
uv pip install -r requirements.txt
```

Install an individual package:

```powershell
uv pip install pandas
```

Update a package:

```powershell
uv pip install --upgrade pandas
```

List installed packages:

```powershell
uv pip list
```

Export installed packages:

```powershell
uv pip freeze > requirements.txt
```

**Note:** `uv pip install -r requirements.txt` manages packages using the requirements file. `uv sync` manages dependencies declared in `pyproject.toml` and `uv.lock`; it does not automatically install packages listed only in `requirements.txt`.

## 🐍 Useful UV Commands

| Command | Description |
|---|---|
| `uv init` | Initialize Python project |
| `uv venv` | Create virtual environment |
| `uv venv --seed` | Create environment with seed packages |
| `uv pip install -r requirements.txt` | Install requirements |
| `uv pip install package-name` | Install individual package |
| `uv pip list` | List installed packages |
| `uv pip freeze` | Display installed package versions |
| `uv run python main.py` | Execute Python script |
| `uv run python` | Open Python interpreter |
| `uv python list` | List available Python versions |
| `uv cache clean` | Clear UV cache |

## 🐙 Git and GitHub Setup

GitHub repository:

https://github.com/ankushk4141/Devops-Zero-to-Hero-with-Ankush

Create a public GitHub repository using GitHub CLI:

```powershell
gh repo create Devops-Zero-to-Hero-with-Ankush --public
```

Connect the local repository to GitHub:

```powershell
git remote add origin https://github.com/ankushk4141/Devops-Zero-to-Hero-with-Ankush.git
```

Check configured remotes:

```powershell
git remote -v
```

Check repository status:

```powershell
git status
```

Stage and commit changes:

```powershell
git add .
git commit -m "Initial project setup"
```

Push the main branch:

```powershell
git push -u origin main
```

For subsequent updates:

```powershell
git add .
git commit -m "Add new learning topics"
git push
```

## 📝 Learning Approach

Each technology will follow a structured, hands-on learning approach:

1. Introduction and fundamentals.
2. Core concepts and architecture.
3. Important commands and their purpose.
4. Practical examples and demonstrations.
5. Real-world implementation scenarios.
6. Troubleshooting and common issues.
7. Interview questions and revision notes.
8. Hands-on exercises.

Jupyter Notebooks (`.ipynb`) will be used as interactive learning documentation wherever suitable.

## 📌 Repository Guidelines

- Maintain topic-wise folders and numbered learning notebooks.
- Keep explanations simple and practical.
- Include commands with their purpose and examples.
- Save useful outputs and observations.
- Use the shared project virtual environment where dependencies are compatible.
- Maintain dependencies in `requirements.txt` for the current workflow.
- Do not commit `.venv/`, secrets or environment-specific files.
- Commit project configuration and dependency files to Git.

## 👨‍💻 Author

**Ankush Singh**  
Senior Cloud & DevOps Engineer

Learning, experimenting and documenting the journey towards mastering DevOps, Cloud Engineering, Automation and modern infrastructure technologies.

**Learn → Practice → Implement → Revise**

GitHub: https://github.com/ankushk4141