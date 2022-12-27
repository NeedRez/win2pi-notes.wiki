# Editing Files on Remote Raspberry Pi
Using [command line editors](https://www.raspberrypi.org/documentation/linux/usage/text-editors.md) like [Nano](https://www.nano-editor.org/) to edit through [SSH](https://thepi.io/how-to-ssh-into-the-raspberry-pi/) is simple and quick to set up but perhaps you want a fancy editor like [Visual Studio Code](https://code.visualstudio.com/)? Firstly, there is a [simple step by step](https://www.hackster.io/Ladvien/editing-raspberry-pi-code-remotely-from-visual-studio-code-9d42e0) if you don't want to dig any deeper. If the link is broken or you want to learn more options (I recommend), read below.

On my systems, this is all I need to do:
* <code>sudo apt install pip</code> (python3-pip will be installed)
* Run VSCode (_Remote VSCode_ extension already installed and enabled since I usually disable this)
* <code>ctrl</code>~ to open terminal
* <code>ssh -R 52698:127.0.0.1:52698 user@domain</code> (PowerShell)
* <code>python -m pip install rmate</code>
* <code>rmate filename</code>

Establishing a [Putty](https://putty.org/) SSH connection is often the first step for developers running on Windows. It is also very useful to [use key pair allowing automatic log-in](https://www.howtoforge.com/ssh_key_based_logins_putty). Use a blank password for private key if you don't care about security or want to deal with [Pageant](https://documentation.help/PuTTY/pageant-start.html). Editing the files could be done quickly with [Nano](https://www.nano-editor.org/) but also you might [install a remote editor server](https://github.com/sclukey/rmate-python) and [connect with SSH tunnel](https://acarril.github.io/posts/ssh-sripts-st3).

# DNS debugging
[Linux Force DHCP Client (dhclient) to Renew IP Address](https://www.cyberciti.biz/faq/howto-linux-renew-dhcp-client-ip-address/)