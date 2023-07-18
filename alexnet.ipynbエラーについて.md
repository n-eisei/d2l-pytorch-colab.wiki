chapter_convolutional‐modern/alexnet.ipynbには、以下のエラー発生が報告されています。
```
ERROR: Unexpected bus error encountered in worker. This might be caused by insufficient shared memory (shm).
```
これは、下記のdockerコマンドで、"--shm-size=500m"で解決できますが、
```
docker run --rm -ti --shm-size=500m --name d2l -p 8188:8188  -v `pwd`:/root/study  sunylab/d2l:1.2
```
alexnet.ipynbには、GPUが使う必要がある。（GPUがなければ、実行時間が非常にかかるので、薦められません）
GPUが付いているPCでしたら、下記のコマンドで、"--gpus all"オプションにとりGPUが使えます。
```
docker run --rm -ti --gpus all --shm-size=500m --name d2l -p 8188:8188  -v `pwd`:/root/study  sunylab/d2l:1.2
```

PCにはGPUがなければ、Colabの環境でGPUを使うことができます。




