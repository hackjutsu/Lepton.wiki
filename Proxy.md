# Proxy

Copy and paste the following snippet to `~/.leptonrc`. Create the file if it does not exist, and don't forget to change the address to your own.

{
  "proxy": {
    "enable": true,
    "address": "socks://localhost:1080"
  }
}

## Home directory on Windows?

The home directory varies on different Windows platforms, but most of the time you can begin with the following path.
```
C:\Users\<CurrentUserName>
```