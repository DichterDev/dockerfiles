# syntax=docker/dockerfile:1
FROM golang:1.24-bookworm as builder

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . ./

ENV CGO_ENABLED=0

RUN go build -ldflags="-s -w" -o server .

FROM scratch

WORKDIR /app

COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=builder /app/server .

EXPOSE 3000

CMD ["./server"]
