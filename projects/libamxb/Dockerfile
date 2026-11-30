FROM debian:bookworm
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      bison build-essential ca-certificates flex git libcap-ng-dev liburiparser-dev m4 pkg-config \
    && rm -rf /var/lib/apt/lists/*

# Build the Ambiorix dependencies in dependency order.
RUN set -eu; \
    for library in libamxc libamxp libamxd; do \
      git clone --branch main "https://gitlab.com/prpl-foundation/components/ambiorix/libraries/${library}.git" "/opt/${library}"; \
      git -C "/opt/${library}" rev-parse HEAD; \
      make -C "/opt/${library}" -j2; \
      make -C "/opt/${library}" install; \
      ldconfig; \
    done

COPY . /src
WORKDIR /src
RUN make -j2 && make install && ldconfig
