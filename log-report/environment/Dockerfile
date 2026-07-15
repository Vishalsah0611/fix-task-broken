# Pin by digest for reproducibility — get the real digest on your machine with:
#   docker pull python:3.11-slim
#   docker inspect --format='{{index .RepoDigests 0}}' python:3.11-slim
FROM python:3.11-slim@sha256:baf89808ec37adeaab83cec287adb4a2afa4a11c1d51e961c7ec737877e61af6

RUN pip install --no-cache-dir pytest==8.4.1 pytest-json-ctrf==0.3.5

WORKDIR /app

COPY access.log /app/access.log
# NOTE: solution_hint.py is intentionally NOT copied here.
# The oracle solution lives only under solution/ and is copied to /solution
# by the oracle agent at runtime — it must never be baked into the agent image.