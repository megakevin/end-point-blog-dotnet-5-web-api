This is an updated .NET 11 version of a demo application originally built for a blog post about developing Web APIs with .NET 5 and ASP.NET Core.

Requires:
1. .NET 11 SDK
2. `dotnet tool install --global dotnet-ef --version 11.0.0`
3. PostgreSQL database called `vehicle_quotes` accessible with username `vehicle_quotes` and password `password`.

If Docker is installed. You can create a new PostgreSQL instance with:

```
docker run -d \
    --name vehicle-quote-postgres \
    -p 5432:5432 \
    --network host \
    -e POSTGRES_DB=vehicle_quotes \
    -e POSTGRES_USER=vehicle_quotes \
    -e POSTGRES_PASSWORD=password \
    postgres
```

Connect to it with: 
```
docker exec -it vehicle-quote-postgres psql -U vehicle_quotes
```
or

```
psql -h localhost -U vehicle_quotes
```

Build database with: `dotnet ef database update`

Build with:
`dotnet build`

Run with:
`dotnet run`
