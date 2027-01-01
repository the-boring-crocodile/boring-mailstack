# Playwright for browser checks (tests/browser); base image pinned by digest.
# The tag names the line the digest belongs to and must match the pip
# package below: without it Dependabot proposed the untagged image's digest,
# an older v1.46.
FROM mcr.microsoft.com/playwright/python:v1.66.1-jammy@sha256:2e238ef186d3563a6caba07252617715a7e315fe152fe021d20fde3bccb66391
RUN pip install --break-system-packages --no-cache-dir playwright==1.64.1 && python3 -c "import playwright"
