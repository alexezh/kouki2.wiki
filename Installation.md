The application consists of 3 parts: 
- kouki2 app itself, 
- LLAVA for image to text
- koukiml for text embedding processing

At this point last two steps require manual installation. 

To install Kouki2 on M1/M2 OSX, download prebuild package and install it. For other platforms you will have to build from source, see [[Building from source](https://github.com/alexezh/kouki2/wiki/Building-from-source)]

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

1. Download [koukiml](https://github.com/alexezh/koukiml.

2. Unzip

3. Run koukiml

```sh
./koukiml
```
