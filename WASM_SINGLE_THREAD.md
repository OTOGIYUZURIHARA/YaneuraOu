# 1スレッド版 WASM ビルド（将棋の教科書 /play 用）

このブランチは [yaneurao/YaneuraOu](https://github.com/yaneurao/YaneuraOu) に、
SharedArrayBuffer（cross-origin isolation）を使わずにブラウザで動かすための変更を加えたものです。
ライセンスは元のやねうら王と同じ GPLv3 です（LICENSE を参照）。

## 変更点
- `YO_SINGLE_THREAD` を定義すると、探索スレッドを作らず、ジョブを呼び出し元で同期的に実行する（thread.cpp）
- 1スレッド版ではスレッド数を常に1にする（thread.cpp）
- isready 中の keep alive 用スレッドを作らない（engine.cpp）
- Makefile に `WASM_SINGLE=1` を追加（-pthread を付けない・スタック 16MB・Module.print / locateFile を受け付ける）
- wasm_pre.js: PThread が無い環境でも terminate できるようにする

## ビルド
Emscripten を入れたうえで、`source` フォルダで次を実行します。

```sh
make COMPILER=em++ TARGET_CPU=WASM YANEURAOU_EDITION=YANEURAOU_ENGINE_MATERIAL \
  MATERIAL_LEVEL=4 WASM_SINGLE=1 EM_INITIAL_MEMORY_SIZE=50331648
```

`source/yaneuraou.js` と `source/yaneuraou.wasm` ができます。
