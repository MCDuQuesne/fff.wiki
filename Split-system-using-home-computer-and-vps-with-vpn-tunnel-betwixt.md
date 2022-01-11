I've set this up a couple times successfully. Using ubuntu 20 on both systems. Mostly follow the [standard install](https://docs.joinpeertube.org/install-any-os). Install all the #PeerTube [dependencies](https://docs.joinpeertube.org/dependencies) on the home box, probably only need nginx on the VPS but I installed all the regular PeerTube dependencies as well.
The first change we need a vpn connection between the local and remote system. There are many ways available, i chose wireguard and used the install script at https://github.com/Nyr/wireguard-install on the remote vps

     wget https://git.io/wireguard -O wireguard-install.sh && sudo bash wireguard-install.sh

I went with default port and dns settings, and named the client computer home. once done it setup the client config at /root/home.conf. list the information with cat

	marc@ubuntu:~$ sudo cat  /root/home.conf
	[Interface]
	Address = 10.7.0.2/24
	DNS = 8.8.8.8
	PrivateKey = iAf6TU7kHp1CyioSVz5rTXy3mCnuQ8Z/9pX0GBks=

	[Peer]
	PublicKey = UHyEr/pXKgMQRYg4u3IsC+2gfns69X8P+qsDnGI36sXc=
	PresharedKey = PYv8c7kHp1CyioSVz5rTXy3mCnuQ8Z/tZERtcjcLgZQ=
	AllowedIPs = 0.0.0.0/0, ::/0
	Endpoint = 209.209.9.184:51820
	PersistentKeepalive = 25

Then on the home computer

    sudo apt install wireguard
Once installed, then paste the configuration information from earlier into /etc/wireguard/wg0.conf

    sudo nano /etc/wireguard/wg0.conf
Now you should be able to bring up the vpn tunnel with

    sudo systemctl start wg-quick@wg0
and set it to start automatically on boot with 

    sudo systemctl enable wg-quick@wg0

Now that the tunnel is up, proceed with normal install on the home computer. When you get to the **PeerTube configuration** section, 2 important changes need to be made. For the IP address needed reference the Address field in the earlier configuration information.
for the listen: section

    listen:
       hostname: '10.7.0.2'
       port: 9000
Then the IP for the proxy should be the other end of the tunnel for the trust_proxy: section

    trust_proxy:
        - '10.7.0.1'

The **webserver** section of the install is done on the VPS server exclusively. The Copying the peertube configuration file command becomes a little more complex since it's downloaded on the home machine. One solution is to paste in the contents of my example [here](https://github.com/MCDuQuesne/fff/blob/main/peertube%20splitconfig)

    sudo nano /etc/nginx/sites-available/peertube
Alternatively you can use the standard file and edit out the optional performance sections at the bottom. Either way, after using the two sed commands, when editing the file, the upstream backend needs to match what was configured in production.yaml

    upstream backend {
        server 10.7.0.2:9000;
    }
When done with **webserver** section, that should be all that's needed on the VPS, and the rest of the setup should complete normally on the Home machine.

Someone wise in nginx could probably improve the caching performance of the VPS server significantly by tweaking the configuration. Using an object store will massively cut down on VPN traffic.








