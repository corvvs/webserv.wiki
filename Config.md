## サンプル
```
http {
    client_max_body_size 4242;
    server {
        listen 127.0.0.1:80;
        server_name "webserv";

        index "index.html" "index.htm";
        location /42tokyo/ {
            limit_except GET {}
            return 301 "https://42tokyo.jp/";
        }
        location /cgi/ {
            exec_cgi on;
            location /cgi/ruby/ {
                cgi_path ".rb" "/usr/bin/ruby";
            }
        }
    }
}
```


## シンプルディレクティブ
名前とパラメータが空白で分けられ、セミコロン(`;`)で終わるもの。

名称 | 説明 | 引数サンプル | 使用可能コンテキスト
-- | -- | -- | --
autoindex | リスト表示するか | `on` | http, server, location
client_max_body_size | ボディの上限 | `1024` | http, server, location
error_page | カスタムエラーページ | `404 /custom_404.html` | http, server, location
index | indexファイル | `index.html` | http, server, location
root | ドキュメントルート | `/root/` | http, server, location
return | リダイレクト | `301 https://42tokyo.jp/` | server, location
upload_store | ファイルアップロード先 | `/upload/` | server, location
listen | IP,ポート,[default_server] | `localhost:80 default_server` | server
server_name | サーバー名 | `webserv` | server
cgi_path | CGIエグゼキュータのパス | `.rb /usr/bin/ruby` | location
exec_cgi | CGIで実行するか | `on` | location
exec_delete | DELETEメソッドでファイル削除するか | `off` | location


## ブロックディレクティブ
シンプルディレクティブと構造は同じ。セミコロンの代わりに`{}`で囲む。<br>
大括弧内に他のディレクティブを持つことが出来る場合は、コンテキストと呼ばれる。

名称 | 説明 | 使用可能コンテキスト
-- | -- | --
http | HTTPサーバーの設定 |
server | バーチャルサーバーの設定 | http
location | パスごとの設定 | server, location
limit_except | 許可するHTTPメソッドの設定 | location

## 実装について

ディレクティブごとの許可されるコンテキストや引数はNginxのものを参考にしています。

以下は独自に追加したディレクティブです。<br>
- cgi_path
- exec_cgi
- exec_delete

### 参考

http://mogile.web.fc2.com/nginx/nginx1.11.8/dev/development_guide.html#config_directives<br>
定義例： https://github.com/nginx/nginx/blob/master/src/http/ngx_http_core_module.c#L290-L295