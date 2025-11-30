The BMAD + [[AgentVibes]] installation of Piper isn't working on OSX on arm64

It's downloading a file dated 2023 from the archived https://github.com/rhasspy/piper 
```
 $ /Users/wsmoak/Projects/deleteme-1127/.claude/hooks/piper-installer.sh
🎤 Piper TTS Installer
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🍎 Detected macOS
📦 Installing Piper TTS...

🍎 Installing Piper TTS from precompiled binaries for macOS...

Detected Apple Silicon (M1/M2/M3)
📥 Downloading Piper from: https://github.com/rhasspy/piper/releases/download/2023.11.14-2/piper_macos_aarch64.tar.gz
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
100 18.2M  100 18.2M    0     0  15.0M      0  0:00:01  0:00:01 --:--:-- 29.1M
✅ Downloaded and extracted successfully
✅ Installed Piper to: /Users/wsmoak/.local/bin/piper

⚠️  Add /Users/wsmoak/.local/bin to your PATH:

   echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
   source ~/.zshrc
/Users/wsmoak/Projects/deleteme-1127

✅ Piper TTS installed successfully!

   Version: dyld[31390]: Library not loaded: @rpath/libespeak-ng.1.dylib
  Referenced from: <65D01FDC-B71E-3786-8B0D-0BFEEC801633> /Users/wsmoak/.local/bin/piper
  Reason: tried: '/usr/local/lib/libespeak-ng.1.dylib' (no such file), '/usr/lib/libespeak-ng.1.dylib' (no such file, not in dyld cache)
unknown

📁 Voice storage location: /Users/wsmoak/.claude/piper-voices

Would you like to download voice models now? [Y/n]
```

I did `brew install espeak-ng`, started a new terminal and it still couldn't find it.  

I symlinked the library to that location and then it complains 

````
$ sudo ln -s $(brew --prefix espeak-ng)/lib/libespeak-ng.1.dylib /usr/local/lib/
Password:

$ piper
dyld[49487]: Library not loaded: @rpath/libespeak-ng.1.dylib
  Referenced from: <65D01FDC-B71E-3786-8B0D-0BFEEC801633> /Users/wsmoak/.local/bin/piper
  Reason: tried: '/usr/local/lib/libespeak-ng.1.dylib' 
    (mach-o file, but is an incompatible architecture (have 'arm64', need 'x86_64')), 
    '/usr/lib/libespeak-ng.1.dylib' (no such file, not in dyld cache)
zsh: abort      piper
```

Not sure if this is a problem with espeak or piper, moving on...