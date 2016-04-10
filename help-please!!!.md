hi
when i starting wifi pumpkin access point it doesnt works
it doesnt starts access point
i using kali 2.0 and internal wifi adapter card

this is the error:
Error: find network interface information 
[*] Using interface: wlan0
Traceback (most recent call last):
  File "Plugins/net-creds/net-creds.py", line 1018, in <module>
    main(parse_args())
  File "Plugins/net-creds/net-creds.py", line 1010, in main
    sniff(iface=conf.iface, prn=pkt_parser, store=0)
  File "/usr/lib/python2.7/dist-packages/scapy/sendrecv.py", line 577, in sniff
    p = s.recv(MTU)
  File "/usr/lib/python2.7/dist-packages/scapy/arch/linux.py", line 485, in recv
    pkt, sa_ll = self.ins.recvfrom(x)
socket.error: [Errno 100] Network is down
![](http://gulf-up.com/do.php?img=81500)