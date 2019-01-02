# Homebrew/Linuxbrew (Reccomend)

## Install gem in your system

```shell
$ brew install --only-dependencies --build-from-source tectonic
$ export DEP_OPENSSL_INCLUDE=$(brew --prefix openssl)/include
$ export PKG_CONFIG_PATH=$(brew --prefix icu4c)/lib/pkgconfig
$ gem install specific_install # To install from GitHub
$ gem specific_install https://github.com/tectonic-typesetting/tectonic-ruby # Install from GitHub
```

## Install gem in your project

```shell
$ brew install --only-dependencies --build-from-source tectonic
$ export DEP_OPENSSL_INCLUDE=$(brew --prefix openssl)/include
$ export PKG_CONFIG_PATH=$(brew --prefix icu4c)/lib/pkgconfig
$ echo 'gem "tectonic", github: tectonic-typesetting/tectonic-ruby' >> Gemfile
$ bundle install --path /path/to/directory/you/want
```

## Debian/Ubuntu

## Install gem in your system

```shell
$ sudo apt-get install libfontconfig1-dev libgraphite2-dev libharfbuzz-dev libicu-dev libssl-dev zlib1g-dev
$ gem install specific_install # To install from GitHub
$ gem specific_install https://github.com/tectonic-typesetting/tectonic-ruby # Install from GitHub
```

## Install gem in your project

```shell
$ sudo apt-get install libfontconfig1-dev libgraphite2-dev libharfbuzz-dev libicu-dev libssl-dev zlib1g-dev
$ echo 'gem "tectonic", github: tectonic-typesetting/tectonic-ruby' >> Gemfile
$ bundle install --path /path/to/directory/you/want
```

## CentOS/Fedora

## Install gem in your system

```shell
$ sudo dnf install fontconfig-devel graphite2-devel harfbuzz-devel libicu-devel openssl-devel zlib-devel
$ gem install specific_install # To install from GitHub
$ gem specific_install https://github.com/tectonic-typesetting/tectonic-ruby # Install from GitHub
```

## Install gem in your project

```shell
$ sudo dnf install fontconfig-devel graphite2-devel harfbuzz-devel libicu-devel openssl-devel zlib-devel
$ echo 'gem "tectonic", github: tectonic-typesetting/tectonic-ruby' >> Gemfile
$ bundle install --path /path/to/directory/you/want
```

# Trouble Shooting

- Installation is success but it doesn't work (`... libharfbuzz-icu.so.0 no such file or directory ...`) ... 
  - Try to set `LD_LIBRARY_PATH`