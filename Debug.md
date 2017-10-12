## Debugging Lepton

### How to enable debug mode?
Lepton has more debug logging when the debug mode is enabled. Put `.leptonrc` in your home directory with following configurations. [Here is a template of `.leptonrc`](https://gist.github.com/hackjutsu/1ad7e4968eb64d881ec9dedd6c0f400b#file--leptonrc).

```json
{ 
    "logger": {
        "level": "debug"
    }
}
```

#### Where is my home directory on Windows? 
[The home directory varies on different Windows platforms](https://stackoverflow.com/a/42966089/3697757), but most of the time you can begin with the following path.

```
C:\Users\<CurrentUserName>
```

### Where to find the logs?
#### Console Log
Open the DevTools to inspect the logs. All GUI specific errors/warnings will show up here.
- Mac/Linux: `Command + Option + I`
- Windows: `Ctrl + Shift + I`

#### Log File
Non-GUI specific errors/warnings will be logged here. The default logger level is `info`, and you can change it to `debug` by enabling the debug mode.
- Mac: `~/Library/Application Support/Lepton/logs`
- Windows: `C:\Users\<username>\AppData\Roaming\Lepton\logs`
- Linux: `~/.cached/Lepton/logs`