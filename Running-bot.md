To start the bot, you can run the command below. Make sure to replace __CONFIG__ with the name of your configuration file.
* Debian/Ubuntu/RedHat/CentOS
  ```
  python3 AIbot.py CONFIG
  ```
* FreeBSD
  ```
  python3.11 AIbot.py CONFIG
  ```

You can also use the __screen__ command to run it in the background and keep it running even after you log out of your session.
* Debian/Ubuntu/RedHat/CentOS
  ```
  screen python3 AIbot.py CONFIG
  ```
* FreeBSD
  ```
  screen python3.11 AIbot.py CONFIG
  ```

To detach from the __screen__ session (leaving your __AI IRC Bot__ running in the background), press __Ctrl + A__ followed by __d__ (for "detach").
If you need to reattach to the screen session later, use the following command:
```
screen -R
```
And if you are not sure if you have detached it previously, use the following command:
```
screen -dR
```
