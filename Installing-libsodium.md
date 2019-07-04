discordrb uses [RbNaCl](https://github.com/crypto-rb/rbnacl) to encrypt voice communication, which uses [libsodium](https://github.com/jedisct1/libsodium) internally. RbNaCl is automatically installed together with discordrb, but libsodium will have to be installed separately. If you're not interested in voice support, it's two line of output you can ignore, don't worry about it!

Alternatively, you can [create a `DISCORDRB_NONACL` environment variable](https://github.com/meew0/discordrb/blob/master/lib/discordrb/voice/network.rb#L10-L21) with any value to suppress the message.

## Linux

If you're on Linux, just install libsodium from your favourite package manager and it should work by itself. Note that, depending on your distribution, you may also need to install development headers.

## Windows

On Windows, follow these steps:

1. Download the latest `libsodium-X.Y.Z-msvc.zip` from [here](https://download.libsodium.org/libsodium/releases/).
2. From the downloaded zip file, extract the `Win32/Release/v120/dynamic/libsodium.dll` file to somewhere.
3. Copy `libsodium.dll` to `C:\Windows\System32\sodium.dll`.

You can also read about process of installation [here](https://github.com/crypto-rb/rbnacl/wiki/Installing-libsodium#windows).

If you are experiencing troubles on Win10 x64, it may be worth trying to put copying same file to `C:\Windows\SysWOW64\sodium.dll`.

## Mac
### Install Homebrew (if you don't already have it)
```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### Install Libsodium
```bash
brew install libsodium
```

## Use Libsodium in your app