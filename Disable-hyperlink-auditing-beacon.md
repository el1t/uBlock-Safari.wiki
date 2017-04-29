## [Background information](http://www.wilderssecurity.com/threads/hyperlink-auditing-aka-a-ping-and-beacon-aka-navigator-sendbeacon.364904/)
Essentially, hyperlink auditing (`<a ping>` attribute) is designed to notify an arbitrary website when you click on a link.

## Why should I disable it?
Apart from the fact that its sole purpose is to notify trackers when you visit a link, Safari does not allow uBlock Origin to intercept these requests. In other words, your filter lists will not work against these requests.

## How do I disable it?
### Safari
As per a [hidden WebKit setting](https://opensource.apple.com/source/WebKit2/WebKit2-7536.30.1/UIProcess/API/gtk/WebKitSettings.cpp.auto.html), run these two lines in your terminal:
```sh
defaults write com.apple.Safari com.apple.Safari.ContentPageGroupIdentifier.WebKit2HyperlinkAuditingEnabled -bool false
```
and restart Safari.

### Safari Technology Preview
Same as above, except replace `com.apple.Safari` with `com.apple.SafariTechnologyPreview`:
```sh
defaults write com.apple.SafariTechnologyPreview com.apple.Safari.ContentPageGroupIdentifier.WebKit2HyperlinkAuditingEnabled -bool false
```
and restart Safari Technology Preview.

## Other browsers
Check out [gorhill's wiki](https://github.com/gorhill/uBlock/wiki/Disable-hyperlink-auditing-beacon) for more information.

## How do I re-enable it/reset to default?
To re-enable, replace `false` with `true` above or delete the key:
```sh
defaults delete com.apple.Safari com.apple.Safari.ContentPageGroupIdentifier.WebKit2HyperlinkAuditingEnabled
```