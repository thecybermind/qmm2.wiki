TODO

Need to checkout [qmm_sdks](https://github.com/thecybermind/qmm_sdks/) to the same location as the qmm2 repo, as well as any plugin source repo that you wish to compile:


```
user@compiling:~/code$ ls -la
total 40
drwxr-xr-x 10 user user 4096 .
drwx------  5 user user 4096 ..
drwxr-xr-x  9 user user 4096 qmm2
drwxr-xr-x 17 user user 4096 qmm_sdks
drwxr-xr-x 10 user user 4096 stub_qmm
```

From there, you should be able to enter the qmm2 directory and either run `make release` or open `msvc/qmm2.sln` in Visual Studio.