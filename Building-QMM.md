TODO

Need to checkout [qmm_sdks](https://github.com/thecybermind/qmm_sdks/) to the same location as the qmm2 repo, as well as any plugin source repo that you wish to compile:


```
user@compiling:~/code$ ls -a
.  ..  qmm2  qmm_sdks  stub_qmm
```

From there, you should be able to enter the qmm2 directory and either run `make release` or open `msvc/qmm2.sln` in Visual Studio.