
# 1. Affirmation: 
“I am automating my way to expert DevOps – CI/CD will make me indispensable.”

# 2. CI/CD Concepts Notes

## Why CI/CD?
- Traditional: Manual builds/tests/deploys → slow, error-prone, silos.
- DevOps Goal: Fast, reliable, frequent releases.

## Key Terms
- **Continuous Integration (CI)**: Developers merge code to main branch often (multiple times/day). Automate build + tests to catch issues early.
- **Continuous Delivery (CD)**: After CI, automate deployment to staging/testing env. Code is always "release-ready".
- **Continuous Deployment**: Go further – auto-deploy to production if tests pass.
- **Pipeline**: Series of automated stages (build → test → deploy).

## CI/CD Pipeline Stages (Typical)
1. Code Commit/Push (trigger)
2. Build (compile code)
3. Test (unit, integration, etc.)
4. Deploy (to env)
5. Monitor/Feedback

## Popular Tools
- Jenkins: Classic open-source server for pipelines (flexible, plugin-heavy).
- GitHub Actions: Native to GitHub, YAML-based, easy for beginners.
- Others: GitLab CI, CircleCI, Azure Pipelines.

## Benefits
- Faster feedback
- Reduced risk
- Higher quality
- Scalable for teams

> In repo on GitHub web:

# 3. Go to Actions tab → Click "New workflow" → Choose "Simple workflow" (or set up yourself).
It will create .github/workflows/main.yml (or similar).

<img width="1080" height="900" alt="image" src="https://github.com/user-attachments/assets/725076b5-474e-4068-b9cc-0ecfd19ffc10" />

# 4. Go to GitHub → Actions tab → See your workflow running! (It will show logs, success/fail).

<img width="664" height="527" alt="image" src="https://github.com/user-attachments/assets/72ded24c-184f-4c00-9bc5-3815012f94e8" />


