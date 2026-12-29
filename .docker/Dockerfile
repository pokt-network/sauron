FROM golang:1.27.5-alpine AS builder

WORKDIR /build

# grpcurl ships in the image for diagnosis. Built here because its release
# binaries carry an older Go standard library.
RUN CGO_ENABLED=0 GOBIN=/build/bin go install github.com/fullstorydev/grpcurl/cmd/grpcurl@v1.9.4

# Copy go mod files
COPY go.mod go.sum ./
RUN go mod download

# Copy source
COPY . .

# Build; VERSION is what `sauron -version` prints
ARG VERSION=dev
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags "-X main.version=${VERSION}" -o sauron .

# Final stage
FROM alpine:latest

RUN apk --no-cache add ca-certificates curl jq wget

WORKDIR /app

COPY --from=builder /build/sauron .
COPY --from=builder /build/bin/grpcurl /usr/local/bin/grpcurl

ENTRYPOINT ["/app/sauron"]
CMD ["-config", "/app/config.yaml"]
