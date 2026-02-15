# Log Monitor - One-Line Commands

One-line commands to detect when a log file stops growing (task finished or stalled).

## Quick Use (Bash/Zsh)

```bash
# Basic: Exit when log stops growing for 2 minutes
last=-1; while true; do curr=$(wc -l <test.log 2>/dev/null || echo 0); if [ "$curr" = "$last" ]; then sleep 120 && [ "$curr" = "$(wc -l <test.log 2>/dev/null || echo 0)" ] && echo "STALE at $(date)" && break; fi; last=$curr; sleep 10; done

# Verbose: Show line count every check
last=-1; while true; do curr=$(wc -l <test.log 2>/dev/null || echo 0); echo "$(date '+%H:%M:%S') Lines: $curr"; if [ "$curr" = "$last" ]; then sleep 120 && [ "$curr" = "$(wc -l <test.log 2>/dev/null || echo 0)" ] && echo "STALE at $(date)" && break; fi; last=$curr; sleep 10; done

# With timeout (max 30 min)
timeout 1800 bash -c 'last=-1; while true; do curr=$(wc -l <test.log 2>/dev/null || echo 0); if [ "$curr" = "$last" ]; then sleep 120 && [ "$curr" = "$(wc -l <test.log 2>/dev/null || echo 0)" ] && echo "STALE" && exit 0; fi; last=$curr; sleep 10; done'
```

## Windows PowerShell

```powershell
# Basic: Exit when log stops growing for 2 minutes
$last=-1; while($true){$curr=(Get-Content test.log -ErrorAction SilentlyContinue).Count; if($curr -eq $last){Start-Sleep 120; if($curr -eq (Get-Content test.log -ErrorAction SilentlyContinue).Count){Write-Host "STALE at $(Get-Date)"; break}}; $last=$curr; Start-Sleep 10}

# Verbose: Show progress
$last=-1; while($true){$curr=(Get-Content test.log -ErrorAction SilentlyContinue).Count; Write-Host "$(Get-Date -Format HH:mm:ss) Lines: $curr"; if($curr -eq $last){Start-Sleep 120; if($curr -eq (Get-Content test.log -ErrorAction SilentlyContinue).Count){Write-Host "STALE"; break}}; $last=$curr; Start-Sleep 10}
```

## Windows CMD

```cmd
@echo off & setlocal enabledelayedexpansion & set last=-1
:loop
for /f %%i in ('type test.log ^| find /c /v "" 2^>nul') do set curr=%%i
if !last!==!curr! timeout /t 120 >nul && for /f %%i in ('type test.log ^| find /c /v "" 2^>nul') do if !curr!==%%i echo STALE & goto done
set last=!curr!
timeout /t 10 >nul
goto loop
:done
```

## As Functions (Add to .bashrc/.zshrc)

```bash
# Add to ~/.bashrc or ~/.zshrc
logmon() {
    local file="${1:-test.log}"
    local stale="${2:-120}"
    local interval="${3:-10}"
    local last=-1 curr
    echo "Monitoring $file (stale after ${stale}s)"
    while true; do
        curr=$(wc -l <"$file" 2>/dev/null || echo 0)
        echo "$(date '+%H:%M:%S') Lines: $curr"
        if [ "$curr" = "$last" ]; then
            sleep "$stale"
            [ "$curr" = "$(wc -l <"$file" 2>/dev/null || echo 0)" ] && echo "STALE at $(date)" && break
        fi
        last=$curr
        sleep "$interval"
    done
}

# Usage: logmon train.log 120 10
```

## PowerShell Function (Add to $PROFILE)

```powershell
# Add to $PROFILE
function LogMon {
    param([string]$File="test.log", [int]$Stale=120, [int]$Interval=10)
    $last = -1
    Write-Host "Monitoring $File (stale after ${Stale}s)"
    while($true) {
        $curr = (Get-Content $File -ErrorAction SilentlyContinue).Count
        Write-Host "$(Get-Date -Format 'HH:mm:ss') Lines: $curr"
        if($curr -eq $last) {
            Start-Sleep $Stale
            if($curr -eq (Get-Content $File -ErrorAction SilentlyContinue).Count) {
                Write-Host "STALE at $(Get-Date)"; break
            }
        }
        $last = $curr
        Start-Sleep $Interval
    }
}

# Usage: LogMon train.log 120 10
```

## BAD Cases - What NOT to Do

```bash
# BAD: Using Python script (overkill for simple monitoring)
log_monitor.py test.log --stale-minutes 1 --verbose

# BAD: Just using 'tail -f' (never exits, can't detect staleness)
tail -f test.log

# BAD: Checking file size (line buffered logs may not change size)
stat -c%s test.log

# BAD: Simple wc -l in a loop (no stale detection)
while true; do wc -l test.log; sleep 10; done
```
