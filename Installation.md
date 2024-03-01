Full text indexing:

1. Download [llava-v1.5-7b-q4.llamafile](https://huggingface.co/jartine/llava-v1.5-7B-GGUF/resolve/main/llava-v1.5-7b-q4.llamafile?download=true) (3.97 GB).

2. Open your computer's terminal.

3. If you're using macOS, Linux, or BSD, you'll need to grant permission 
for your computer to execute this new file. (You only need to do this 
once.)

```sh
chmod +x llava-v1.5-7b-q4.llamafile
```

4. If you're on Windows, rename the file by adding ".exe" on the end.

5. Run the llamafile. e.g.:

```sh
./llava-v1.5-7b-q4.llamafile -ngl 9999
```

To install text embedding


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
