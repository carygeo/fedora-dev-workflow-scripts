# Fedora Dev Workflow Scripts

Portable scripts for setting up a Fedora Atomic COSMIC-friendly developer workflow.

## Scripts

- `fedora-atomic-cosmic-dev-bootstrap.sh`
  - Minimal host bootstrap for Atomic variants
  - Toolbox-first developer stack installation

- `dotfiles-safe-link.sh`
  - Safer symlink deployment for dotfiles
  - Automatic timestamped backups before relinking

## Usage

```bash
bash fedora-atomic-cosmic-dev-bootstrap.sh
bash dotfiles-safe-link.sh ~/Repos/github.com/carygeo/dotfiles-mischa
```
