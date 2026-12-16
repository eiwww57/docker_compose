FROM golang:1.16
WORKDIR /usr/src/app

COPY . .
RUN go build
RUN go test ./app_test.go

CMD ["./server"]
