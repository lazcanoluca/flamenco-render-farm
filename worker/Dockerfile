FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    ca-certificates \
    curl \
    tar \
    \
    # Core runtime
    libglib2.0-0 \
    libstdc++6 \
    \
    # X / input / windowing (Blender still links these)
    libx11-6 \
    libxext6 \
    libxrender1 \
    libxi6 \
    libxrandr2 \
    libxinerama1 \
    libxcursor1 \
    libxkbcommon0 \
    libsm6 \
    \
    # OpenGL / EGL (software)
    libgl1 \
    libegl1 \
    libegl-mesa0 \
    libgl1-mesa-dri \
    mesa-utils \
    \
    && rm -rf /var/lib/apt/lists/*

RUN useradd -m flamenco

WORKDIR /opt

RUN curl -L \
    https://flamenco.blender.org/downloads/flamenco-3.8.2-linux-amd64.tar.gz \
    -o flamenco.tar.gz \
    && tar -xzf flamenco.tar.gz \
    && rm flamenco.tar.gz \
    && mv flamenco-* flamenco \
    && chown -R flamenco:flamenco /opt/flamenco

RUN ln -s /blender/blender /usr/bin/blender

USER flamenco
WORKDIR /opt/flamenco

CMD ./flamenco-worker --manager "$FLAMENCO_MANAGER_URL"

