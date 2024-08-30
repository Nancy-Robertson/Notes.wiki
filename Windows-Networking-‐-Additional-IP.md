Adding a static IP address to a network interface on Windows is done with netsh utility.

```
netsh interface ipv4 set interface interface="Ethernet" dhcpstaticipcoexistence=enabled
```

I was trying to make it work on WiFi for laptops to have direct access to DMZ and did not get it to fully work.

The IP is added and I see the extra gateway in the settings, but pings to server on DMZ does not work.

References:
* Linux method (works in Pintendre) https://justaddpower.happyfox.com/kb/article/320-adding-a-static-route-to-macos/
* Windows static routing () https://www.howtogeek.com/22/adding-a-tcpip-route-to-the-windows-routing-table/
* MacOS () https://td.usnh.edu/TDClient/60/Portal/KB/ArticleDet?ID=784
* Theory https://docs.pexip.com/admin/deployment_examples.htm
* Windows netsh - https://www.quora.com/Is-it-possible-to-use-both-DHCP-and-static-IP-on-one-computer-at-the-same-time
  * https://superuser.com/questions/719268/how-to-get-network-ip-address-via-windows-command-prompt 
  * https://www.howtogeek.com/103190/change-your-ip-address-from-the-command-prompt/
  * https://superuser.com/questions/679134/add-a-static-ip-alias-to-a-dhcp-interface-on-windows-8-and-above
  * using powershell - https://www.pdq.com/blog/how-to-use-powershell-to-set-static-and-dhcp-ip-addresses/