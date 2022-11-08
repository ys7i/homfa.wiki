## Clone
```sh
$ git clone --recursive git@github.com:ys7i/homfa.git
```

## Submoduleのclone
> clone時に```--recursive```をつけ忘れた場合
```sh
$ git submodule update --init --recursive
```

## Build
```sh
$ mkdir build
$ cd build
$ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ .. && make
```

## オフラインアルゴリズムの実行
```sh
$ cd build
$ ./bin/benchmark offline --spec ../test/01.spec --in ../test/01-01.in --bootstrapping-freq 30000 --ap 2
```