If you need to install Go from source (because there isn't a binary for your platform at https://golang.org/dl) then this might help. You will need:

- [git](https://git-scm.com/), to clone the GitHub repository
- C toolchain, to compile the Go compiler

If your Linux distro is based on Debian (Ubuntu, Raspbian, Mint, others):

```
$ sudo apt-get install git build-essential
```

### Install the [Go programming language](https://golang.org/) version 1.4
```sh
$ git clone https://go.googlesource.com/go ~/go1.4
$ cd ~/go1.4/src
$ git checkout go1.4.3
$ ./all.bash
```

### Install the Go programming language version 1.5 (this requires Go 1.4; [long story](https://docs.google.com/document/d/1OaatvGhEAq7VseQ9kkavxKNAfepWy2yhPUBs96FGV28/view))
```sh
$ git clone https://go.googlesource.com/go ~/go1.5
$ cd ~/go1.5/src
$ git checkout go1.5.1
$ ./all.bash
```

### Configure Go
```sh
$ echo ‘export GOPATH=$HOME/go’ >> ~/.profile
$ echo ‘PATH="$PATH:$HOME/go1.5/bin:$GOPATH/bin"’ >> ~/.profile
$ source ~/.profile
$ go version
go version go1.5.1 linux/arm
```