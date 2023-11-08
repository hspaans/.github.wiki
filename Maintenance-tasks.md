Maintaining repositories is important to keep the relevant otherwise they must be archived. This way it allows to plan and rollout new features.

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
- [ ]  Drop `.github/workflows/typescript-node-lint.yml` [#101](https://github.com/hspaans/.github/issues/101)

## Ansible Role

- [ ]  Add Ubuntu 24.04 to roles

## Molecule Container Images

- [ ]  Add Ubuntu 24.04

# Autumn 2023 Cleanup

## General

- [ ]  Bump to Terraform 1.6
- [ ]  Bump to Python 3.10
- [ ]  Bump to Debian 12 (bookworm)

## Repository .github

- [ ]  Bump versions for Ansible Playbook CI

## Ansible Role

- [ ]  Drop Debian 10 (buster)
- [ ]  Drop tmpfs from ``molecule/{debian,ubuntu}/molecule.yml``
- [ ]  All plays should be named. ansible-lint(name[play])
  - [ ]   ``tests/test.yml``
- [ ]  use FQCN for builtin module actions: ``apt``, ``yum``, ``package``
  - [ ]   ``molecule/resources/playbooks/prepare.yml``

## Molecule Container Images

None

# Spring 2023 Cleanup

## Repository .github

None

## Ansible Roles

- [ ]  Drop support for Debian 9 and before
- [ ]  Drop support for Ubuntu 18.04
- [ ]  Drop support for all CentOS versions
- [ ]  Drop support for non-LTS distribution Fedora
- [ ]  Set min_ansible_version: 7.0.0 in meta/main.yml
- [ ]  Remove .github/stale.yml file
- [ ]  Add/update devcontainer configuration
- [ ]  Remove ``open-pull-requests-limit: 10`` from ``.github/dependabot.yml``

## Molecule Container Images

- [ ]  Drop Ubuntu 18.04

# Open Items

- [ ]  ``ansible-lint`` should be installed for the Ansible Language Server to work correctly
- [ ]  integrate action [Dependency Review](https://github.com/marketplace/actions/dependency-review) into workflows
  - [ ]  Create file ``OWNER/REPOSITORY/dependency-review-config.yml@master``
