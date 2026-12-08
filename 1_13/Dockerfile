FROM golang:1.16.15
EXPOSE 8080
WORKDIR /srv/app/
COPY . .
RUN go version
RUN go build
RUN go test ./...
CMD ["./server"]
