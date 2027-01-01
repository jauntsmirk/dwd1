# Golang 1.16 as the base image
FROM golang:1.16

EXPOSE 8080

WORKDIR /usr/src/app

# Copy all of the source code
COPY . .

# Build the project (creates a binary named "server")
RUN go build

# Run go tests
RUN go test ./...

# Execute the project
CMD ["./server"]
