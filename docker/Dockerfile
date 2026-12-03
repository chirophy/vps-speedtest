# syntax=docker/dockerfile:1
FROM golang:1.27-trixie AS build
WORKDIR /src
ENV CGO_ENABLED=0 GOTOOLCHAIN=local
COPY main.go main_test.go ./
RUN go vet main.go main_test.go \
    && go test -c -o /tmp/app.test main.go main_test.go \
    && go build -trimpath -ldflags="-s -w" -o /tmp/vps-speedtest main.go

FROM debian:trixie-slim
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iperf3 tzdata \
    && rm -rf /var/lib/apt/lists/* \
    && install -d -m 0770 -o 99 -g 100 /data
ENV TZ=Asia/Shanghai
COPY --from=build /tmp/vps-speedtest /usr/local/bin/vps-speedtest
COPY nodes.example.json /usr/share/vps-speedtest/nodes.example.json
USER 99:100
RUN --network=none --mount=type=bind,from=build,source=/tmp/app.test,target=/tmp/app.test \
    iperf3 --version && VERIFY_IPERF3=1 /tmp/app.test -test.v -test.timeout=90s
WORKDIR /data
VOLUME ["/data"]
EXPOSE 8123/tcp
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD ["/usr/local/bin/vps-speedtest", "--health"]
ENTRYPOINT ["/usr/local/bin/vps-speedtest"]
