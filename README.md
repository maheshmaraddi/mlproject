# End-to-End ML Project

This repository is for an end-to-end machine learning project.

## Requirements

- Python 3.8 or later
- Windows PowerShell
- Git

## Setup

Clone the repository:

```powershell
git clone https://github.com/maheshmaraddi/mlproject.git
cd mlproject
```

Create a virtual environment:

```powershell
py -3.8 -m venv venv
```

If Python 3.8 is not installed, install it first:

```powershell
winget install --exact --id Python.Python.3.8
```

Then create and activate the environment:

```powershell
py -3.8 -m venv venv
.\venv\Scripts\Activate.ps1
python --version
```

If PowerShell blocks the activation script:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\Activate.ps1
```

## Install Dependencies

After activating the virtual environment, install project packages:

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The `requirements.txt` file must exist in the project root before running this command.

## Run the Project

Run the project's main Python file:

```powershell
python app.py
```

The exact command may change as project files are added.

## Deactivate the Virtual Environment

```powershell
deactivate
```
