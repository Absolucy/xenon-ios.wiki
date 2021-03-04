It's possible to automatically launch the Xenon server when logging on!

### Windows

1. Press the Windows key and R at the same time.
2. The Run menu should pop up, type in `shell:startup` and press enter

![](https://i.imgur.com/wAMHN0z.png)

3. Drag and drop your `xenon-client.exe` into the resulting folder!

![](https://i.imgur.com/3tQB3iA.png)

## macOS

1. Launch System Preferences
2. Select "Users & Groups"
3. Go to "Login Items" under your user
4. Drop the Xenon app into the list

![](https://i.imgur.com/8MDyHzy.gif)

## Linux

The packages for Xenon should come with a systemd user service, so just `sudo systemctl enable --now --user xenon-client`.