Run mitmweb as a service on macOS

File: ~/Library/LaunchAgents/org.mitmproxy.mitmweb.plist

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>org.mitmproxy.mitmweb</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/mitmweb</string>
        <string>--no-web-open-browser</string>
        <string>--web-port</string>
        <string>8081</string>
        <string>--web-iface</string>
        <string>127.0.0.1</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/tmp/mitmweb.stdout.log</string>
    <key>StandardErrorPath</key>
    <string>/tmp/mitmweb.stderr.log</string>
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>0</integer>
        <key>Minute</key>
        <integer>0</integer>
    </dict>
</dict>
</plist>
```

File: /etc/newsyslog.d/mitmproxy.conf
```text
# logfilename                      [owner:group]    mode count size  when  flags
/tmp/mitmweb.stdout.log            :                644  7     10240 * J
/tmp/mitmweb.stderr.log            :                644  7     10240 * J
```

```
launchctl unload ~/Library/LaunchAgents/org.mitmproxy.mitmweb.plist 2>/dev/null
```

```
launchctl load ~/Library/LaunchAgents/org.mitmproxy.mitmweb.plist
```

```
sudo newsyslog -F /tmp/mitmweb.stdout.log
```