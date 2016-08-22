Special thanks to [Fernando Birra](https://github.com/fpb) for finding out and testing how to do it.

# Building

Install xcode command line tools

```
xcode-select --install
```

Install home-brew

```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" < /dev/null 2> /dev/null
```

Install pkg-config via homebrew

```
brew install pkg-config
```

Install libusb via homebrew

```
brew install libusb
```

Setup pkg-config to find system libraries

```
export PKG_CONFIG_PATH=/usr/local/Library/ENV/pkgconfig/10.10
```

Note: replace 10.10 with whatever is the latest OS X version appearing listed under pkgconfig

Build kalenji_reader

```
git clone https://github.com/ColinPitrat/kalenji-gps-watch-reader.git
cd kalenji-gps-watch-reader
make
```

# Using

See [instructions for Linux](https://github.com/ColinPitrat/kalenji-gps-watch-reader/wiki/Install-and-use-(Linux)#on-move-510-and-710).
