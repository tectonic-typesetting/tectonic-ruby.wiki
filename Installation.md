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

