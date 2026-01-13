# Build stage
FROM golang:1.23-alpine AS builder

WORKDIR /app

# Install build dependencies
RUN apk add --no-cache gcc musl-dev

# Copy go mod files
COPY go.mod go.sum ./
RUN go mod download

# Copy source code
COPY . .

# Build the application
RUN CGO_ENABLED=1 GOOS=linux go build -o server ./cmd/server/server.go

# Runtime stage
FROM alpine:3.19

WORKDIR /app

# Install runtime dependencies
RUN apk add --no-cache ca-certificates

# Copy binary from builder
COPY --from=builder /app/server .

# Create directory for SQLite databases
RUN mkdir -p /app/data

# Environment variables with defaults
ENV PORT=8080
ENV SQLITE_PATH=/app/data/lti.db
ENV VALIDATION_SQLITE_PATH=/app/data/validation.db
ENV SCORES_SQLITE_PATH=/app/data/scores.db
ENV ROSTER_SQLITE_PATH=/app/data/roster.db
ENV LOG_LEVEL=info

EXPOSE 8080

CMD ["./server"]
