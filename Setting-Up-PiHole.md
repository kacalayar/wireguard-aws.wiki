# Note down your wireguard’s server IP address
Type the following command:<br>
`$ ip a show dev wg0`<br>
if you following the wireguard installation here , ip should be 10.0.0.1/24<br>
You also need to provide wg0 as an interface name including your default gateway IP address such as 192.168.2.1 (this is different for every server , save your own by below command):<br>
`$ ip r | grep default`<br>
`default via 192.168.2.1 dev br0 onlin`

# Install PI-HOLE
Run the install command as follows:<br>
`$ wget -O basic-install.sh https://install.pi-hole.net`<br>
`$ sudo bash basic-install.sh`
You will see progress on screen as follows:<br>
![](https://miro.medium.com/max/1198/0*MQXe_14mVDMyHBbH.jpg)

This installer will transform your device into a network-wide ad blocker. The Pi-hole is a SERVER so it needs a STATIC IP ADDRESS to function properly.
## CHOOSE AN INTERFACE FOR PI-HOLE: wg0 (select and press ‘space’ then enter)
## SELECT PROTOCOLS FOR DNS SERVER
![](https://miro.medium.com/max/1198/0*4eYqv1IeX7hiSL2x.jpg)
## SETUP A STATIC IP ADDRESS (SELECT NO)
![](https://miro.medium.com/max/1198/0*b_55Xkp9PW4rZArU.png)<br>
Next enter Wireguard’s server IP address as follows:<br>
![](https://miro.medium.com/max/1198/0*W1GTq6SAbXPXEm3e.png)<br>
Finally enter your default router/gateway IP address:<br>
![](https://miro.medium.com/max/1198/0*jdcEzf-tRzA6JCno.png)<br>
Confirm the settings:<br>
![](https://miro.medium.com/max/1198/0*lzoMEbxRAb4f45Rv.png)<br>
## SETUP UPSTREAM DNS IP ADDRESS
![](https://miro.medium.com/max/1198/0*PibfgGg05O0O38mu.png)
> In case if you have an apache2 or any other server install then dont install the lighttpd server comes with pihole
And you are done:<br>
![](https://miro.medium.com/max/1198/0*7-pHJ14Kt_z-Vdiv.png)<br>

### Test it
Type the following command on Pi-hole to see if DNS is working or not:<br>
`$ host cyberciti.biz 10.8.0.1`<br>
Sample outputs:<br>
`Using domain server:`<br>
`Name: 10.8.0.1`<br>
`Address: 10.8.0.1#53`<br>
`Aliases: `<br>
`cyberciti.biz has address 75.126.153.202`<br>
`cyberciti.biz mail is handled by 1 aspmx.l.google.com.`<br>
`cyberciti.biz mail is handled by 10 aspmx2.googlemail.com.`<br>
`cyberciti.biz mail is handled by 10 aspmx3.googlemail.com.`<br>
`cyberciti.biz mail is handled by 5 alt1.aspmx.l.google.com.`<br>
`cyberciti.biz mail is handled by 5 alt2.aspmx.l.google.com.`<br>
Now try to lookup ad server IP address:<br>
`$ host pagead2.googlesyndication.com 10.8.0.1`
Sample outputs:<br>
`Using domain server:`<br>
`Name: 10.8.0.1`<br>
`Address: 10.8.0.1#53`<br>
`Aliases: `<br>
`pagead2.googlesyndication.com has address 10.8.0.1`<br>
As you can see 10.8.0.1 is not a valid public IP address hence any ads coming from pagead2.googlesyndication.com will be served by our own Pi-hole.
> You can open pihole Admin Console at: YOUR_SERVER_IP/admin<br>
> use the default password pihole shows after installation<br>
## Configuring Pihole with Wireguard
Its very simple, Open the tunnel you created on client side ,edit it<br>
Put pihole ip (10.0.0.1) in the DNS instead of 1.1.1.1 or whatever was there previously and save
restart wireguard on server<br>
you may have to edit ubuntu firewall or you can simply disable it by<br>
> sudo ufw disable<br>

At this point everything should be working. Enjoy ad-free personal VPN service! Cheers