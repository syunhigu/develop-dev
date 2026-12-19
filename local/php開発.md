# php開発
## phpbrewインストール、初期化、bashの設定
```bash
curl -L -O https://github.com/phpbrew/phpbrew/releases/latest/download/phpbrew.phar
chmod +x phpbrew.phar
sudo mv phpbrew.phar /usr/local/bin/phpbrew
phpbrew init
echo 'source ~/.phpbrew/bashrc' >> ~/.bashrc
sudo mkdir -p /opt/phpbrew
phpbrew init --root=/opt/phpbrew
phpbrew lookup-prefix homebrew
```
## インストール出来るバージョン一覧を確認
```bash
phpbrew known
```
## 指定バージョンのインストール
```bash
phpbrew install [バージョン] +default
```
- 7.3系のインストール
```bash
phpbrew install 7.3.17 +default
```
## 足りないソフトウェア（does not exist.）をbrew installコマンドでまとめてインストール
```bash
brew install libxml2 bzip2 mhash curl
```
- エラー内容
```bash
configure: error: zip support requires ZLIB. Use --with-zlib-dir=<DIR> to specify prefix where ZLIB include and library are located
#※参考
# https://qiita.com/martini3oz/items/30a42f96f78c13b6eca4
#インストールコマンド
phpbrew install 7.2 +default +dbs +openssl=/usr/local/opt/openssl +bz2="$(brew --prefix bzip2)" +zlib="$(brew --prefix zlib)"
phpbrew install 7.3.17 +default +dbs +openssl=/usr/local/opt/openssl +bz2="$(brew --prefix bzip2)" +zlib="$(brew --prefix zlib)"
#listコマンドで一覧を確認
phpbrew list
#一時的に切り替え
phpbrew use 7.2.3
#永続的に切り替える
phpbrew switch 7.2.3
```

---
## phpenvインストール
```bash
brew install phpenv
#※brewではうまく行かないため、githubからインストール
git clone https://github.com/CHH/phpenv.git
phpenv/bin/phpenv-install.sh
```
- .bash_profileに追記及び反映
```bash
vi .bash_profile
export PATH="$HOME/.phpenv/bin:$PATH"
eval "$(phpenv init -)"
source .bash_profile
```
## php-buildインストール
```bash
git clone https://github.com/CHH/php-build.git $HOME/.phpenv/plugins/php-build
```
- インストール可能なバージョンを確認
phpenv install --list
- インストール済みのバージョン一覧
```bash
phpenv versions
```
- 事前にインストールするもの
※phpenvでインストールする際に色々足りないと出るので、Homebrew経由で、以下をインストール
```bash
brew install re2c
brew install openssl
brew install bison
brew install libxml2
brew install autoconf
brew install automake
brew install icu4c
brew install libjpeg
brew install libpng
brew install libmcrypt
brew install bzip2 libiconv zlib curl
brew install bison@2.7
echo 'export PATH="/usr/local/opt/bison@2.7/bin:$PATH"' >> ~/.bash_profile
```
- default_configure_options環境に合わせ適宜修正
```bash
vi .phpenv/plugins/php-build/share/php-build/default_configure_options

〜内容〜
--without-pear
--with-gd
--enable-sockets
# jpeg-dirの変更
--with-jpeg-dir=/usr/local/opt/libjpeg
# png-dirの変更
--with-png-dir=/usr/local/opt/libpng
--enable-exif
--enable-zip
--with-zlib
# zlib-dirの変更
--with-zlib-dir=/usr/local/opt/zlib
# bz2-dirの指定
--with-bz2=/usr/local/opt/bzip2
--enable-intl
--with-kerberos
--with-openssl
--enable-soap
--enable-xmlreader
--with-xsl
--enable-ftp
--enable-cgi
# curl-dirの指定
--with-curl=/usr/local/opt/curl
# tidy-dirの指定
--with-tidy=/usr/local/opt/tidy-html5
--with-xmlrpc
--enable-sysvsem
--enable-sysvshm
〜内容ここまで〜
#任意のバージョンをインストール
#PHP 7.1.4に切り替える場合
source .bash_profile
phpenv global 7.1.4
phpenv local 7.1.4
phpenv rehash
php -vphpenv install 7.3.17
#※PHP7.3は --without-libzip オプションが無いとmac内のlibzipライブラリを探す為、付属のlibzipを利用するようオプションを付与する必要があります。
#エラー内容
configure: error: Please reinstall libedit - I cannot find readline.h
#コマンド
PHP_BUILD_CONFIGURE_OPTS="--with-libedit=$(brew --prefix libedit)" phpenv install -v 7.3.17
#PHP 7.4系に切り替える場合
brew install autoconf bzip2 icu4c krb5 libedit libiconv libjpeg libpng libxml2 libzip oniguruma openssl@1.1 pkg-config tidy-html5
PKG_CONFIG_PATH="/usr/local/opt/krb5/lib/pkgconfig:/usr/local/opt/icu4c/lib/pkgconfig:/usr/local/opt/libedit/lib/pkgconfig:/usr/local/opt/libjpeg/lib/pkgconfig:/usr/local/opt/libpng/lib/pkgconfig:/usr/local/opt/libxml2/lib/pkgconfig:/usr/local/opt/libzip/lib/pkgconfig:/usr/local/opt/oniguruma/lib/pkgconfig:/usr/local/opt/openssl@1.1/lib/pkgconfig:/usr/local/opt/tidy-html5/lib/pkgconfig" PHP_BUILD_CONFIGURE_OPTS="--with-bz2=/usr/local/opt/bzip2 --with-iconv=/usr/local/opt/libiconv" phpenv install 7.4.5
```
