WIP - more detail coming

Need to checkout [qmm_sdks](https://github.com/thecybermind/qmm_sdks/) to the same location as the qmm2 repo, as well as any plugin source repo that you wish to compile:


```bash
user@compiling:~/code$ git clone https://github.com/thecybermind/qmm2.git
    Cloning into 'qmm2'...
    remote: Enumerating objects: 1886, done.
    remote: Counting objects: 100% (287/287), done.
    remote: Compressing objects: 100% (186/186), done.
    remote: Total 1886 (delta 214), reused 162 (delta 101), pack-reused 1599 (from 1)
    Receiving objects: 100% (1886/1886), 856.25 KiB | 3.55 MiB/s, done.
    Resolving deltas: 100% (1406/1406), done.
user@compiling:~/code$ git clone https://github.com/thecybermind/qmm_sdks.git
    Cloning into 'qmm_sdks'...
    remote: Enumerating objects: 929, done.
    remote: Counting objects: 100% (740/740), done.
    remote: Compressing objects: 100% (542/542), done.
    remote: Total 929 (delta 250), reused 670 (delta 186), pack-reused 189 (from 1)
    Receiving objects: 100% (929/929), 1.49 MiB | 5.66 MiB/s, done.
    Resolving deltas: 100% (326/326), done.
user@compiling:~/code$ git clone https://github.com/thecybermind/stub_qmm.git
    Cloning into 'stub_qmm'...
    remote: Enumerating objects: 286, done.
    remote: Counting objects: 100% (26/26), done.
    remote: Compressing objects: 100% (18/18), done.
    remote: Total 286 (delta 7), reused 19 (delta 5), pack-reused 260 (from 1)
    Receiving objects: 100% (286/286), 70.11 KiB | 2.34 MiB/s, done.
    Resolving deltas: 100% (139/139), done.
user@compiling:~/code$ ls -a
.  ..  qmm2  qmm_sdks  stub_qmm
user@compiling:~/code$
```

From there, you should be able to enter the qmm2 directory and either run `make release` or open `msvc/qmm2.sln` in Visual Studio.