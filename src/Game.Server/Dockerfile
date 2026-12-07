FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

COPY ["src/Game.Core/Game.Core.csproj", "src/Game.Core/"]
COPY ["src/Game.Server/Game.Server.csproj", "src/Game.Server/"]
RUN dotnet restore "src/Game.Server/Game.Server.csproj"

COPY ["contracts/", "contracts/"]
COPY ["src/Game.Core/", "src/Game.Core/"]
COPY ["src/Game.Server/", "src/Game.Server/"]
RUN dotnet publish "src/Game.Server/Game.Server.csproj" -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish .

ENV GAME_SERVER_URL=http://0.0.0.0:5000
EXPOSE 5000

ENTRYPOINT ["dotnet", "Game.Server.dll"]