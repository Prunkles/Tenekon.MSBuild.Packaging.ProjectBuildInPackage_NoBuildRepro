## Steps to reproduce

1. `dotnet pack ./ProjectB/ProjectB.csproj` — does work
2. `dotnet pack ./ProjectB/ProjectB.csproj --no-build` — does not work
3. `dotnet pack ./ProjectB/ProjectB.csproj --no-build /p:BuildProjectReferences` — does work

