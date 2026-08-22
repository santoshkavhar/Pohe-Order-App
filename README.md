# Pohe Order App using Kafka

## Run the docker by the following command:
`
docker pull apache/kafka:3.7.0 ;
docker run -p 9092:9092 apache/kafka:3.7.0 ;
`

## Run the producer/worker by following command:
`
go run main.go
`

## Hit these below curl request for the orders:
`
curl -X POST http://localhost:3000/order \
     -H "Content-Type: application/json" \
     -d '{
        "customerName":"John Wick",
        "poheType":"Nagpuri"
     }'
`

`
curl -X POST http://localhost:3000/order \
     -H "Content-Type: application/json" \
     -d '{
        "customerName":"Jack Reacher",
        "poheType":"Dadape"
     }'
`
