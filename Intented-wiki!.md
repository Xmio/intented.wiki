### Test execute
	`POSTGRES_URL="postgres://postgres@localhost:5432?sslmode=disable" go test ./...`
	`POSTGRES_URL="postgres://postgres@localhost:5432?sslmode=disable" go test ./... > log`
### Build
	`go build ./...`
	`go get -v -t ./...`
### Run
	`DATABASE_URL="postgres://postgres@localhost:5432/intented?sslmode=disable" go run server/main.go`