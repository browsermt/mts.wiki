# Documentation 
## API
- [[BergamotAPI]]

## Intgemm8 Models
- [[How to Set up an Intgemm8 Model]]

## Compilation instructions
### Debian buster
```bash
sudo apt-get install cmake libprotobuf17 libprotobuf-dev libepoxy-dev autoconf2.13 nasm clang libpulse-dev yasm libopenblas-dev libgconf2-dev libdbus-glib-1-dev libalsaplayer-dev libatk-bridge2.0-dev

```
Install MKL, somehow. Then compile with

```
cmake .. -DUSE_SENTENCEPIECE=ON -DCOMPILE_CUDA=OFF -DPROTOBUF_LIBRARY=/usr/lib/x86_64-linux-gnu/libprotobuf.so -DPROTOBUF_INCLUDE_DIR=/usr/include -DPROTOBUF_PROTOC_EXECUTABLE=/usr/bin/protoc -DUSE_FBGEMM=OFF
```