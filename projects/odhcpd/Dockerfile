FROM debian:bookworm
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates cmake git libjson-c-dev pkg-config \
    && rm -rf /var/lib/apt/lists/*

# Use the OpenWrt libraries, including its smaller libnl implementation.
RUN set -eu; \
    for library in libubox ubus uci libnl-tiny; do \
      git clone --depth 1 "https://github.com/openwrt/${library}.git" "/opt/${library}"; \
      git -C "/opt/${library}" rev-parse HEAD; \
      cmake -S "/opt/${library}" -B "/opt/${library}" \
        -DCMAKE_BUILD_TYPE=RelWithDebInfo -DBUILD_LUA=OFF -DBUILD_EXAMPLES=OFF; \
      cmake --build "/opt/${library}" --parallel 2; \
      cmake --install "/opt/${library}"; \
      ldconfig; \
    done

COPY . /src
WORKDIR /src
RUN cmake -S . -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo \
      -DCMAKE_C_FLAGS=-fno-omit-frame-pointer -DUBUS=ON -DDHCPV4_SUPPORT=ON \
    && cmake --build build --parallel 2
