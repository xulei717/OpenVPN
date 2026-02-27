## 1.Trying to connect...
```
refer: 
https://www.reddit.com/r/OpenVPN/comments/wsfj2f/error_calling_protect_method_on_socket_macos_124/

solution: 
$ sudo launchctl load -w /Library/LaunchDaemons/org.openvpn.client.plist

$ ps auxww | grep ovpnagent
you SHOULD see: 1. /Library/Frameworks/OpenVPNConnect.framework/Versions/Current/usr/sbin/ovpnagent (owned by root)

reason:
OpenVPN Connect 的系统后台服务没有在开机时被 launchd 正确注册/启用，所以 App 启动时找不到 ovpnagent，导致一直连不上；你手动 load 把 daemon 拉起来后就恢复正常。

如果以后升级系统又出问题
只需要执行一次：
sudo launchctl enable system/org.openvpn.client
sudo launchctl kickstart -k system/org.openvpn.client
不用再 load。
```