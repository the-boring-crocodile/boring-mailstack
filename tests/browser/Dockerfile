# Playwright for browser checks (tests/browser); base image pinned by digest.
# The tag names the line the digest belongs to and must match the pip
# package below: without it Dependabot proposed the untagged image's digest,
# an older v1.46.
FROM mcr.microsoft.com/playwright/python:v1.65.2-jammy@sha256:7e9810288d8bc47548fa6f73da3734396788e55caa84c9f6b415b56e06018827
RUN pip install --break-system-packages --no-cache-dir playwright==1.64.1 && python3 -c "import playwright"
