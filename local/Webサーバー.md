# Webサーバー
## 元から入っているapache停止
```bash
sudo apachectl stop
sudo launchctl unload -w /System/Library/LaunchDaemons/org.apache.httpd.plist
```
- apache検索
```bash
brew search httpd
```
- apacheインストール
```bash
brew install httpd
```
- apache conf
```bash
vi /usr/local/etc/httpd/httpd.conf
#apacheドキュメントルート
/usr/local/var/www
```
- apache起動
```bash
sudo brew services start httpd
```
- apache停止
```bash
sudo brew services stop httpd
```
