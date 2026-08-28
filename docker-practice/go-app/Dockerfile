FROM golang AS build 
WORKDIR /app
copy go.mod  main.go .
RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o app .

FROM scratch 
COPY --from=build /app/app .
EXPOSE 8080
CMD ["./app"]
