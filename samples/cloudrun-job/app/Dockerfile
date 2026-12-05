FROM python:3.15-slim@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e

# python:3.13-slim moved its base OS from Debian 12 (bookworm) to Debian 13
# (trixie) on 2026-11-08 (same tag, new digest) — this pin's zlib1g build
# (1:1.3.dfsg+really1.3.1-1+b1) predates the +deb13u1 security update fixing
# CVE-2026-76844/CVE-2026-85091 (Trivy HIGH). Unpinned on purpose, the base
# digest above stays the anchor — see cloudrun-bastion/app/Dockerfile for the
# same pattern.
RUN apt-get update && apt-get upgrade -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*

ENV PYTHONUNBUFFERED=True

WORKDIR /app

COPY job.py .

# job.py is stdlib-only: drop pip, whose vendored msgpack/setuptools/urllib3
# carry open HIGH CVEs (Trivy) and are never used at runtime.
RUN python -m pip uninstall -y pip

RUN useradd -r -u 1000 appuser
USER appuser

CMD ["python", "job.py"]
