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
Colab環境で、"!pip install d2l==1.0.0-beta0"の代わりに、下記のように、d2lライブラリをインストールする必要です、
```
!pip install setuptools==65.5.0 pip==21
!pip install d2l==1.0.0-beta0
```
また、Colab環境でGPUを有効するために、
メニューの[ランタイム] --> [ランタイムタイプの変更]を開いて、GPU(T4/)を選んでください。それで、alexnet.ipynbの実行が通れます。

大学内であれば、研究室のGPU付サーバ（ http://133.43.172.225/ ）のアクセスも解放していますが、動作を確認するために使ってもいいです。
（インスタントが同時に一人しか使えません）


