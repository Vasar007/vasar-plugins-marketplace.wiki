# Plugin: desktop-sounds

Use a different sound for each client on one Windows PC. One alert marks the end of a main response. Another signals a request for permission.
Background work can continue after a response. An alert never grants permission.

The [desktop-sounds 0.1.0 package](https://github.com/Vasar007/vasar-plugins-marketplace/tree/main/essentials/desktop-sounds) contains no audio. Installation alone leaves both clients silent.

## Set up one client

1. Follow [[Getting-Started]] for your client. Use Windows PowerShell 5.1 and Python 3.11 or later.
2. Follow the [Windows guide](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/essentials/desktop-sounds/references/windows.md) to prepare a private sound pack. Use clips that you have permission to play.
3. Read the event list for [Claude Code](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/essentials/desktop-sounds/references/claude-code.md) or [Codex](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/essentials/desktop-sounds/references/codex.md).
4. Preview the changes. If you see a conflict, keep the current setup until you identify all sound sources.
5. Enable only the client you chose. For a second client, repeat the steps with another pack.

## Change or remove alerts

The local controls let you mute alerts or change their volume. They leave the system volume alone.
After a plugin update, follow the refresh steps in the Windows guide.

Run `remove` for each client before you uninstall the package. Removing the package alone leaves the local hooks active.
The removal step keeps your clips. If you edited a hook, follow the recovery steps in the guide.
