Duplicacy is written in Go.  If you have Go installed you can run the following command to build from the latest source:

```
go get -u github.com/gilbertchen/duplicacy/...
```

The executable named `duplicacy` will then be created under `$GOPATH/bin`.

You can also build the executable manually after running the go get command.
```
cd $GOPATH/src/github.com/gilbertchen/duplicacy
go build duplicacy/duplicacy_main.go
```

The executable will be created under `$GOPATH/src/github.com/gilbertchen/duplicacy` with the name `duplicacy_main`.

To download the pre-built executable, please visit the [releases page](https://github.com/gilbertchen/duplicacy-cli/releases/latest) and select the binary that works for your platform.

# Build on macOS

To build from source on macOS, Xcode must be installed because one of the dependency libraries, `github.com/gilbertchen/keyring` requires cgo for security reasons (see [#136](https://github.com/gilbertchen/duplicacy/issues/136) for details).  If you don't want to install Xcode, you can switch to `github.com/tmc/keyring` (the original library that `github.com/gilbertchen/keyring` was forked from) by modifying this line in `src/duplicacy_keyring.go`:
```
    "github.com/gilbertchen/keyring"
```
to
```
    "github.com/twc/keyring"
```

# Build from a fork

If you fork the repository `github.com/gilbertchen/duplicacy` and clone the fork locally as `github.com/yourusername/duplicacy`, please remember that `duplicacy/duplicacy_main.go` still imports from `github.com/gilbertchen/duplicacy/src`, so any changes you make under `github.com/yourusername/duplicacy/src` will have no effect when building the executable.  Therefore, the recommended way is to clone your fork into the original namespace:

```
git clone https://github.com/yourusername/duplicacy $GOPATH/src/github.com/gilbertchen/duplicacy
```

# Cross compile

An example for some NAS boxes - ARM, Debian with 64k pages:
```
cd $GOPATH/src/github.com/gilbertchen/duplicacy
env GOARCH=arm GOOS=linux go build -o duplicacy_linux64k_arm --ldflags "-R 65536" -v duplicacy/duplicacy_main.go
```
