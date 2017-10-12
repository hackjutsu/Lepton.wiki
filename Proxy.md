# Proxy

Copy and paste the following snippet to `~/.leptonrc`. Create the file if it does not exist, and don't forget to change the address to your own.
```JSON
{
  "proxy": {
    "enable": true,
    "address": "socks://localhost:1080"
  }
}
```
## Home directory on Windows?

[The home directory varies on different Windows distributions](https://stackoverflow.com/questions/9228950/what-is-the-alternative-for-users-home-directory-on-windows-command-prompt/42966089#42966089), but most of the time you can begin with the following path.
```
C:\Users\<CurrentUserName>
```