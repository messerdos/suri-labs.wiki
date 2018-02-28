In this exercise you need to create a virtual private network (VPN) between two machines: Mikrotik ROS and Fedora Server. You should use [VirtualBox](https://www.virtualbox.org/) as long as you don't have Mikrotik RouterBoard and a dedicated machine for Fedora Server.

1. We need to install [Mikrotik ROS](https://download2.mikrotik.com/routeros/6.41.2/chr-6.41.2.ova). Download CHR image and simply import the appliance into VirtualBox. 
Initial Mikrotik configuration:
```
/ip address add interface=ether2 address=172.25.0.254/24 
/ip firewall nat add action=masquerade chain=srcnat out-interface=ether1 
/ip dns 
set allow-remote-requests=yes 
set servers=8.8.8.8 
/system ntp client set server-dns-names=time.google.com 
```
Change interface and ip address if you need. 
2. Installation of Fedora Server goes beyond the scope of the work, so you need to do it on your own. Read the [docs](https://docs.fedoraproject.org/f27/install-guide/). 

Additionally you need to install openvpn package:
```
dnf install openvpn
```
3. Set a new virtual network adapter for both machines like shown below 
<p align="center"> 
<img src="https://github.com/messerdos/suri-labs/blob/master/docs/images/iface.png" width="400" />
</p>
4. Generate  keys and certificates with <a href="https://github.com/OpenVPN/easy-rsa">Easy-rsa</a>. 

```
cd ./easy-rsa/easyrsa3/ && ./easyrsa init-pki &&
./easyrsa build-ca &&
./easyrsa gen-req server nopass && ./easyrsa gen-req client nopass &&
./easyrsa sign-req server server && ./easyrsa sign-req client client &&
./easyrsa gen-dh
```
 
You will be asked for a password, pick a strong one. Then enter it when requested.
5. Configure ROS as an openvpn server. 
Upload ca.crt and server key and certificate to mikrotik and import them. 
```
/certificate import passphrase="your_strong_password" file-name=ca.crt 
/certificate import passphrase="server_key_pass_or_blank" file-name=server.crt
/certificate import passphrase="server_key_pass_or_blank" file-name=server.key
/ppp secret add name=vagrant password=vagrant service=any disabled=no local-address=192.168.16.5 remote-address=192.168.16.6
```
Last line adds openvpn user and password with associated ip address. 

6. Setup openvpn client on Fedora Server.
Upload ca.crt and client key and certificate to the server and place them in `/etc/openvpn/client` folder. 
You also need this client config file.
```
client
proto tcp
dev tun
remote 172.25.0.254 1194
resolv-retry infinite
nobind
user nobody
group nobody
persist-key
persist-tun

ca /etc/openvpn/client/ca.crt
cert /etc/openvpn/client/client.crt
key /etc/openvpn/client/client.key

auth-user-pass /etc/openvpn/client/auth.cfg
remote-cert-tls server

cipher AES-256-CBC
verb 3
```
File `/etc/openvpn/client/auth.cfg` contains `username:password` of your mikrotik openvpn configuration. 

7. Enable openvpn client on startup and start it.
```
systemctl enable -f openvpn@client
systemctl start openvpn@client
```

Check your setup by ping your mikrotik within openvpn tunnel. 
Reboot your machine and check once again if everything goes right. 
#