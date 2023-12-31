Kouki2 is implemented as DotNet local service providing storage and access to file system with UI built in React. By default the service only accepts connections from localhost; but can be extended to bind to public IPs. There is no authentication or HTTPS; so if you decide to expose it on the network, it is better to put it under Ngix or similar frontend service. Kouki2 stores metadata in two sqlite databases: photo and thumbnails.

Installation:
- install DotNet Core
- cd kouki2/cs
- dotnet build koukisrv.csproj
- dotnet run

UI is built from web directory. 
- install nodejs
- go to web directory and run "npm install"
- run "npm run build" to produce build
- copy to web/build to cs/wwwroot directory 
