FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    ca-certificates curl tar \
    libglib2.0-0 libxrender1 libxext6 libsm6 libgl1 \
    && rm -rf /var/lib/apt/lists/*

RUN useradd -m flamenco

WORKDIR /opt

RUN curl -L https://flamenco.blender.org/downloads/flamenco-3.8.2-linux-amd64.tar.gz \
    -o flamenco.tar.gz \
 && tar -xzf flamenco.tar.gz \
 && rm flamenco.tar.gz \
 && mv flamenco-* /opt/flamenco-dist

# binary lives OUTSIDE the mounted dir
RUN ln -s /opt/flamenco-dist/flamenco-manager /usr/local/bin/flamenco-manager

USER flamenco

WORKDIR /opt/flamenco

EXPOSE 8080

CMD ["flamenco-manager"]

