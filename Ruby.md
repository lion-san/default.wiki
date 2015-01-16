# 環境系
## LinuxへのRuby and Rails環境導入まとめ

## gitのインストール
 `$ sudo apt-get install git`

## rbenvのインストール
 `$ sudo apt-get install rbenv`

## rbenv install コマンドのインストール
`$ git clone git://github.com/sstephenson/ruby-build.git`

`$ cd ruby-build`

`$ sudo ./install.sh`

`$ rbenv install 1.9.2-p290`

## OpenSSLをインストールしてあるはずなのにOpenSSLがないんじゃない？って言われてます。 実は足りないのはlibssl-devです。
`$ sudo apt-get install libssl-dev`

## PATHの設定
`$ export PATH=$HOME/.rbenv/bin:$PATH`

`$ eval "$(rbenv init -)"`

## rubyのインストール
`$ rbenv global 2.0.0-p247`

`$ rbenv rehash`

`$ ruby --versionssl-dev`

## railsのインストール

## bundlerのインストール
`$ gem install bundler` 

`$ rbenv rehash`

`$ bundle -v`
