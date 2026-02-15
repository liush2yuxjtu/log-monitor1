# log-monitor1

One-line shell commands to monitor log files and detect when they stop growing (task finished or stalled).

## Quick Start

### Bash/Zsh
```bash
last=-1; while true; do curr=$(wc -l <test.log 2>/dev/null || echo 0); if [ "$curr" = "$last" ]; then sleep 120 && [ "$curr" = "$(wc -l <test.log 2>/dev/null || echo 0)" ] && echo "STALE" && break; fi; last=$curr; sleep 10; done
```

### PowerShell
```powershell
$last=-1; while($true){$curr=(Get-Content test.log -ErrorAction SilentlyContinue).Count; if($curr -eq $last){Start-Sleep 120; if($curr -eq (Get-Content test.log -ErrorAction SilentlyContinue).Count){Write-Host "STALE"; break}}; $last=$curr; Start-Sleep 10}
```

### Windows CMD
See [references/examples.md](references/examples.md)

## Documentation

- [SKILL.md](SKILL.md) - Full documentation
- [references/examples.md](references/examples.md) - Extended examples and shell functions

## Why "1" in the name?

**One line** - No scripts to install, no dependencies. Just copy-paste a single command.
