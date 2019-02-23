# Editing Files on Remote Raspberry Pi
Firstly, there is a [simple step by step](https://www.hackster.io/Ladvien/editing-raspberry-pi-code-remotely-from-visual-studio-code-9d42e0) if you don't want to dig any deeper. If the link is broken or you want to learn more options (I recommend), read below.

Establishing a [Putty](https://putty.org/) [SSH connection](https://thepi.io/how-to-ssh-into-the-raspberry-pi/) is often the first step for developers running on Windows. It is also very useful to [use key pair allowing automatic log-in](https://www.howtoforge.com/ssh_key_based_logins_putty). Use a blank password for private key if you don't care about security or want to deal with Pageant. Editing the files could be done quickly with [Nano](https://www.nano-editor.org/) but also you might [install a remote editor server](https://github.com/sclukey/rmate-python) and [connect with SSH tunnel](https://acarril.github.io/posts/ssh-sripts-st3).

#DNS debugging
[Linux Force DHCP Client (dhclient) to Renew IP Address](https://www.cyberciti.biz/faq/howto-linux-renew-dhcp-client-ip-address/) https://stackoverflow.com/questions/330395/dns-problem-nslookup-works-ping-doesnt