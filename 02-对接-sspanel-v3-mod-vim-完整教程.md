## 一键安装&更新
```
bash <(curl -Ls https://blog.sprov.xyz/soga.sh)
```
或者，两个都可以
```
bash <(curl -Ls https://raw.githubusercontent.com/sprov065/soga/master/install.sh)
```

## 配置soga

第一次安装完成后，编辑配置文件，配置文件位置在 /etc/soga/soga.conf

```
type=sspanel-v3-mod-vim                      # 目前支持 sspanel-v3-mod-vim，其它面板以后更新支持
api=webapi                                   # 目前支持 webapi 对接，数据库对接以后更新支持
webapi_url=https://xxx.com/                  # webapi url，填写面板主页地址
webapi_mukey=xxxx                            # webapi key
node_id=1                                    # 节点id
soga_key=                                    # 授权key，社区版无需填写，最多支持88用户，商业版无限制
cert_file=                                   # 证书公钥文件路径，以后更新支持自动申请证书，若未开启tls则无需填写
key_file=                                    # 证书密钥文件路径，以后更新支持自动申请证书，若未开启tls则无需填写
user_conn_limit=0                            # 限制用户IP数，0代表无限制，默认会优先使用面板设置的限制IP数，在部分旧版面板下可能会获取不到，则使用这个值
```

## 配置前端节点

节点地址格式：
>无CDN域名或IP;外部连接的端口;alterId;(tcp或ws);(tls或不填);path=/xxx|host=xxxx.com|server=xxx.com|inside_port=xxx|outside_port=xx

tcp 示例，请注意后面有两个分号
>非CDN域名或者ip;12345;2;tcp;;

tcp + tls 示例
>非CDN域名或者ip;12345;2;tcp;tls;

ws 示例，若不用CDN，可以去掉host
>非CDN域名或者ip;80;2;ws;;path=/xxx|host=CDN域名

ws + tls 示例，若不用CDN，可以去掉host
>非CDN域名或者ip;443;2;ws;tls;path=/xxx|host=CDN域名

nat机 ws
>非CDN域名或者ip;NAT外部端口;2;ws;;path=/xxx|host=CDN域名

nat机 ws + tls，大部分商家不支持80和443访问，所以不能用CDN
>非CDN域名或者ip;NAT外部端口;2;tls;ws;path=/xxx|host=域名|inside_port=NAT内部端口
