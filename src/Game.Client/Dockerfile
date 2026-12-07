FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

COPY ["src/Game.Core/Game.Core.csproj", "src/Game.Core/"]
COPY ["src/Game.Client/Game.Client.csproj", "src/Game.Client/"]
RUN dotnet restore "src/Game.Client/Game.Client.csproj"

COPY ["contracts/", "contracts/"]
COPY ["src/Game.Core/", "src/Game.Core/"]
COPY ["src/Game.Client/", "src/Game.Client/"]
RUN dotnet publish "src/Game.Client/Game.Client.csproj" -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/runtime:10.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish .

ENTRYPOINT ["dotnet", "Game.Client.dll"]