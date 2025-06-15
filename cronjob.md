## cronjob work

```
cronctl() {
  local cmd="$1" shift || true
  case "$cmd" in
    add)     (crontab -l 2>/dev/null; echo "$*") | crontab - ;;
    remove)  (crontab -l | grep -vFx "$*")       | crontab - ;;
    list)    crontab -l ;;
    *)       echo "Usage: cronctl {add|remove|list} \"cron line\"";;
  esac
}
```