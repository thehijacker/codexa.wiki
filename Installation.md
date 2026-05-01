# Installation

## Quick Start with Docker (Recommended)

1. Copy the sample compose file:

`cp docker-compose.sample.yaml docker-compose.yaml`

2. Generate a strong JWT secret:

node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
# or
openssl rand -hex 64