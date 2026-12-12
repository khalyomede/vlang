FROM alpine:3.25.0 AS build

WORKDIR /opt/v

RUN apk add --no-cache make git musl-dev gcc gc-dev
RUN git clone --depth 1 --single-branch --branch master https://github.com/vlang/v .
RUN make
RUN /opt/v/v symlink

FROM alpine:3.25.0

COPY --from=build /opt/v /opt/v
COPY --from=build /usr/local/bin /usr/local/bin

ENV CC="gcc"
ENV VFLAGS="-cc gcc"

RUN apk add --no-cache \
    gcc \
    gc-dev \
    musl-dev \
    openssl-dev \
    git && \
    adduser -D -h /home/v -s /bin/sh v && \
    chmod 755 /opt/v && \
    mkdir -p /home/v && \
    chown v:v /home/v
