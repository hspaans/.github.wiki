Maintaining repositories is important to keep the relevant otherwise they must be archived. This way it allows to plan and rollout new features.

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

# Autumn 2023 Cleanup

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

# Open Items

- [ ]  ``ansible-lint`` should be installed for the Ansible Language Server to work correctly
- [ ]  integrate action [Dependency Review](https://github.com/marketplace/actions/dependency-review) into workflows
  - [ ]  Create file ``OWNER/REPOSITORY/dependency-review-config.yml@master``
