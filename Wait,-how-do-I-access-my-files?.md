# Wait, how do I access my files?

Normally, Xenon should add itself to your native file explorer on Windows/Linux after connecting and sending a notification.

On macOS, you may get an "unsecure connection" prompt - accept this and log in as a guest. Do not worry, this is simply due to the way that Xenon tells your own computer about itself, **the actual connection to your phone is secure**!

However, if you do not get this prompt automatically, you will need to manually add the Xenon client to your file explorer. This is an easy process, you will simply need to remember the URL "**http://localhost:4200**" (change port 4200 if you changed it in `config.toml`), and follow the appropiate guide. There is ***no username/password***!:

 * [Windows](https://www.maketecheasier.com/map-webdav-drive-windows10/) ([archive](https://web.archive.org/web/20210228173318/https://www.maketecheasier.com/map-webdav-drive-windows10/))
 * [macOS](https://support.apple.com/guide/mac-help/connect-disconnect-a-webdav-server-mac-mchlp1546/mac) ([archive](https://web.archive.org/web/20210228173041/https://support.apple.com/guide/mac-help/connect-disconnect-a-webdav-server-mac-mchlp1546/mac))
 * [Linux / Ubuntu](https://help.dreamhost.com/hc/en-us/articles/216473527-Accessing-WebDAV-with-Mac-OS-X-and-Linux) ([archive](https://web.archive.org/web/20210228173600/https://help.dreamhost.com/hc/en-us/articles/216473527-Accessing-WebDAV-with-Mac-OS-X-and-Linux))

Ensure you have some [mounts](Mounts) created, else you'll just have an empty folder!

![](https://i.imgur.com/jK1PjS0.png)