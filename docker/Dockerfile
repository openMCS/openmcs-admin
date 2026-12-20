#
# OpenMCS Licence Information : AGPL-3.0-or-later
#

# The MCX Admin service for OpenMCS labs: built on the OpenMCS development image (openMCS/openmcs-server
# docker/Dockerfile.dev), run on a slim Ubuntu image like the servers.
FROM openmcx-dev:0.7 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN go vet ./... && go test ./... && CGO_ENABLED=0 go build -trimpath -o /install/ ./cmd/...

# Runtime: the two programs are static Go binaries; curl for the health check, Python for the lab tools that run
# their helper in this image (openmcs-server tests/integration/admin_helper.py).
FROM ubuntu:26.04@sha256:da6fc2be547864451aa253836dd926da33623312df4a9a243e35dc877c378a78
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl python3 \
    && rm -rf /var/lib/apt/lists/*
COPY --from=build /install/ /usr/local/bin/
COPY LICENSE NOTICE /usr/share/doc/openmcx-admin/
LABEL org.opencontainers.image.licenses="AGPL-3.0-or-later" \
      org.opencontainers.image.source="https://github.com/openMCS/openmcs-admin"
ENTRYPOINT ["mcxadmin-server"]
