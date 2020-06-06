# 确保v2board版本在1.2.5及以上

## 一键安装&更新
```
bash <(curl -Ls https://blog.sprov.xyz/soga.sh)
```
或者，两个都可以
```
bash <(curl -Ls https://raw.githubusercontent.com/sprov065/soga/master/install.sh)
```

## 第一步，设置节点
**如果传输协议为 Websocket，务必要点击<传输协议>旁的<编辑配置>，并填写以下内容，path 可以自定义，以 / 开头**
```
{
  "path": "/"
}
```

## 第二步，配置 soga

第一次安装完成后，编辑配置文件，配置文件位置在 /etc/soga/soga.conf

```
type=v2board                                 # 必填这个
server_type=trojan                           # 必填这个
api=webapi                                   # 目前支持 webapi 对接，数据库对接以后更新支持
webapi_url=https://xxx.com/                  # 填写面板主页地址
webapi_mukey=xxxx                            # v2board面板-系统配置-服务端-通信密钥
node_id=1                                    # 节点id
soga_key=                                    # 授权key，社区版无需填写，最多支持88用户，商业版无限制
cert_file=                                   # 证书公钥文件路径，以后更新支持自动申请证书，若未开启tls则无需填写
key_file=                                    # 证书密钥文件路径，以后更新支持自动申请证书，若未开启tls则无需填写
user_conn_limit=0                            # 限制用户连接数，0代表无限制，v2board 必填！！！
user_speed_limit=0                           # 用户限速，0代表无限制，单位 Mbps，v2board 必填！！！
check_interval=100                           # 同步前端用户、上报服务器信息等间隔时间（秒），近似值
```

## 第三步、启动 soga
```
soga start
```

若出现启动失败的情况，使用 soga log 查看错误信息

加入我们：[Telegram群组](https://t.me/soga_v2ray)

购买商业版：[联系sprov](https://t.me/sprov)