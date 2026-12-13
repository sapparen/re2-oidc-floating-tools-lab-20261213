# RE2 floating Python tools OIDC lab

Controlled reproduction of unversioned Python release tooling executing inside a GitHub Actions job with `id-token: write`. The lab uses a loopback package index and publication endpoint, a real ephemeral GitHub OIDC identity for the non-sensitive `pypi` audience, and an exact synthetic publication token. It does not access RE2, PyPI, or third-party data.
