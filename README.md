To install the script run the below commands in the terminal. Make sure you are in the ~ (home) directory first.

```sh
curl -L https://github.com/WynnMB/BashMenu/releases/download/release/ff -o ff
```
```sh
sudo mv ff /bin/ff
```
```sh
sudo chmod +x /bin/ff
```
```sh
mkdir FFMPEG
```
Now copy any FFMPEG scripts you want to appear in the menu into the FFMPEG directory. They will appear in alphabetical order. Make sure their filenames end in .sh or the menu script will ignore them.

Run **ff** in the terminal to launch the script.

Bash scripts can't be run directly from the file manager on some Linux distributions. E.g. Linux Mint Xfce can't run scripts via it's default file manager Thunar. Using this menu script will allow you to run scripts from your FFMPEG directory. Without needing to copy/paste the name of the script file. And without needing to combine them all into one massive script.
