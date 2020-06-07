## 详细图文教程（推荐）

https://blog.sprov.xyz/2020/06/06/sspanel-uim-v2ray-trojan/

## 一键安装&更新
```
bash <(curl -Ls https://blog.sprov.xyz/soga.sh)
```
或者，两个都可以
```
bash <(curl -Ls https://raw.githubusercontent.com/sprov065/soga/master/install.sh)
```

## 第一步，配置 soga

第一次安装完成后，编辑配置文件，配置文件位置在 /etc/soga/soga.conf

```
type=sspanel-uim                             # 必填这个
server_type=trojan                           # 必填这个
api=webapi                                   # 目前支持 webapi 对接，数据库对接以后更新支持
webapi_url=https://xxx.com/                  # webapi url，填写面板主页地址
webapi_mukey=xxxx                            # webapi key
node_id=1                                    # 节点id
soga_key=                                    # 授权key，社区版无需填写，最多支持88用户，商业版无限制
cert_file=                                   # 证书公钥文件路径，以后更新支持自动申请证书，若未开启tls则无需填写
key_file=                                    # 证书密钥文件路径，以后更新支持自动申请证书，若未开启tls则无需填写
user_conn_limit=0                            # 限制用户IP数，0代表无限制，默认会优先使用面板设置的限制IP数，在部分旧版面板下可能会获取不到，则使用这个值
trojan_remote_addr=127.0.0.1                 # trojan 反代地址，防止主动探测，务必搭建一个http服务
trojan_remote_port=80                        # trojan 反代端口，防止主动探测，务必搭建一个http服务
```

## 第二步，配置前端节点地址

### 节点地址格式：
```
域名或IP;port=连接端口#偏移端口  (偏移端口可选)
```

### 示例：
>未加入偏移端口，后端实际监听443端口，用户连接443端口
```
hk.aaa.com;port=443
```

### nat 示例
>加入偏移端口后，后端实际监听12345端口，用户连接443端口
```
hk.aaa.com;port=443#12345
```


## 第三步、启动 soga
```
soga start
```

若出现启动失败的情况，使用 soga log 查看错误信息

加入我们：[Telegram群组](https://t.me/soga_v2ray)

购买商业版：[联系sprov](https://t.me/sprov)