# Antigravity / VS Code setup

Muse cannot access your local Antigravity install, so run these once on your computer.

## Clone both repos side by side
```bash
mkdir soham-portfolio && cd soham-portfolio
git clone https://github.com/sohamDLuffy/football-data-analysis.git
git clone https://github.com/sohamDLuffy/software-engineering-portfolio.git
```
Open `soham-portfolio.code-workspace` (in either repo) in Antigravity/VS Code: File > Open Workspace from File. Install recommended extensions when prompted (Python, Intelephense, Laravel).

## Pull latest
```bash
git -C football-data-analysis pull
git -C software-engineering-portfolio pull
```

## Run tests in IDE
- Football: open football-data-analysis, Terminal > Run Task > "Test all football projects", or Run and Debug > "Test: all football projects".
- CRM: open software-engineering-portfolio, Run Task > "Test CRM", or debug "Test: CRM (pytest)".
- E-Training: `cd e-training-module && composer install && php vendor/bin/phpunit --testdox` (needs PHP 8.2+ and Composer), or Run Task > "Test E-Training (PHPUnit)".

## Python setup
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate   macOS/Linux: source .venv/bin/activate
pip install pytest
for f in football-data-analysis/projects/*/requirements.txt; do pip install -r "$f"; done
pip install -r software-engineering-portfolio/crm-sales-automation/requirements.txt
```
Select the .venv interpreter: Ctrl+Shift+P > Python: Select Interpreter.
