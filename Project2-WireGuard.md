# Thomsen Tech Journal

## Stated Goal of the Assignment

Comprehensively document your actions and the configurations necessary on edge01 or jump, traveler and mgmt02.  Submit a link to a google drive or Canvas Studio based video that demonstrates your successful connection to mgmt02 via VPN.  The video should also quickly walk the viewer through your build documentation.

## Boxes Used

### **MGMT02**

* The endpoint and the goal of the RDP

### **EDGE01 (and technically FW-MGMT)**

* Firewalls used in order to allow the connections through and a peer to the Wireguard connection

### **TRAVELER**

* Installed the wireguard client to be the interface for the Tunnel


# Steps in Detail and with Pictures!

## Install Wireguard on both edge01 as well as traveler. 

Edge01: ```sudo apt install wireguard```

![image](https://user-images.githubusercontent.com/71229951/229372529-e569758a-577f-457b-87bc-aec26718e37c.png)


Traveler: [Wireguard Install](https://www.wireguard.com/install/)

![image](https://user-images.githubusercontent.com/71229951/229372594-a470bd23-43fa-4ef8-8ec1-84e7586b454d.png)



## On Traveler, create a new tunnel (mgmt02-tun)

![image](https://user-images.githubusercontent.com/71229951/229372611-8a149313-990b-4d35-b638-3a4cb68fa008.png)

_```Ctrl+N``` or Right click and add empty tunnel_

## Create a new interface on edge01

![image](https://user-images.githubusercontent.com/71229951/229372747-9450b3f4-acab-43ac-bd0c-1712ef4831c6.png)

### Broken Down 

```
address: enter of tunnel address
peer: traveler-david (self-explanitory)
allowed-ips: the ending of the tunnel 
port: 51820 - listening address for Wireguard
public key - Traveler's public key 
private key - Edge01's private key
```

## Config the Traveler Wireguard interface (and test!!)

![image](https://user-images.githubusercontent.com/71229951/229373111-3416324b-0f2f-4f1b-83bd-425987bc27ac.png)

### Broken Down 

```
Interface:
Public key = Travelers public key
PrivateKey = Travelers private key


Peer (aka EDGE01)
PublicKey = Edge's Public Key
AllowedIPs = The beginning of the tunnel, the MGMT network.
Endpoint = Traveler's IP : Wireguard Listening Port
```

## Created the Firewall rules on Edge/FW-MGMT

### LAN-2-VPN
![image](https://user-images.githubusercontent.com/71229951/229373568-44832746-5122-4571-a9a4-863c318564f1.png)
> Rule 1 in order to allow the established connection through LAN to the VPN

### VPN-2-LAN
![image](https://user-images.githubusercontent.com/71229951/229373712-b37ce4fa-7bb0-4d93-a9f8-f2f176b5e0fb.png)

### Broken Down 

```
destination address: mgmt2's ip address
destination port: RDP port
source address: End of the tunnel address. 
```

### LAN-2-MGMT
![image](https://user-images.githubusercontent.com/71229951/229374410-7a32bba2-36e7-47e0-bd9e-71d25c08ae20.png)
> Rule 30 allows RDP for MGMT02

## RDP

- Enable RDP on Windows

- On traveler, open RDP and type in MGMT02's address

- Log in

- The End!

## 

[Wireguard Quickstart](https://www.wireguard.com/quickstart/)

[Wireguard Conf](https://bootstrap-it.com/wireguard-vpn/)

[Wireguard in Five Min](https://www.freecodecamp.org/news/build-your-own-wireguard-vpn-in-five-minutes/)

[OpenAI Playground](https://platform.openai.com/overview)

[Eric's TJ (Worked with him on 4/1/23)](https://github.com/FlameSpyro/Tech-Journal/wiki/SEC-350-Enterprise-and-Network-Security-Controls)




