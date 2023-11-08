# Sprint 2024 Cleanup

## General

- [ ]  Bump to Terraform 1.7
- [ ]  Revert to `pip` instead of `pipenv` for Python projects
- [ ]  Implement GitHub Action`pip-audit` for Python projects:
```yaml
  pip-audit:
    name: Pip Audit
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Run pip-audit
        uses: pypa/gh-action-pip-audit@v1.0.8
        with:
          inputs: requirements.txt
```

## Repository .github

- [ ]  Bump versions for Ansible Playbook CI

## Ansible Role

- [ ]  Add Ubuntu 24.04 to roles

## Molecule Container Images

- [ ]  Add Ubuntu 24.04