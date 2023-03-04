dotnet ef dbcontext scaffold "Host=127.0.0.1;Database=PetWebDb;Username=postgres;Password=2" Npgsql.EntityFrameworkCore.PostgreSQL -o Models1

--data-annotations

dotnet tool install --global dotnet-ef

dotnet add package Microsoft.EntityFrameworkCore.Design

dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL


