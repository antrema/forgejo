# forgejo
Forgejo

Docker image of Forgejo with the antrema CA certificates.

- Base image: `codeberg.org/forgejo/forgejo` (fixed tag in `Dockerfile`).
- Published image: `ghcr.io/antrema/forgejo`. Push a Git tag equal to the
  Forgejo version (for example `17.0.4`) to publish the image with this tag.
- Dependabot opens a pull request when a new Forgejo version is out.
