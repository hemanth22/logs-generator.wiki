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

## Only Addjob

```
#!/usr/bin/env bash
#
# add_cron.sh — Idempotently add a cron job for the **current user**.
# Usage:  ./add_cron.sh "0 * * * * /usr/local/bin/backup.sh"
#         sudo ./add_cron.sh "*/5 * * * * root /usr/bin/healthcheck"   # when run as root
#----------------------------------------------------------------------------------

set -euo pipefail

JOB_STRING="$1"                                # The exact cron line to add
CRON_TEMP="$(mktemp)"

# 1. Grab the user’s existing crontab (silently ignore “no crontab” error).
crontab -l 2>/dev/null > "$CRON_TEMP" || true

# 2. Check whether the job already exists (idempotency FTW).
if grep -Fxq "$JOB_STRING" "$CRON_TEMP"; then
    echo "✓ Cron job already present — nothing to do."
    rm "$CRON_TEMP"
    exit 0
fi

# 3. Append, sort (prevents duplicates), install.
{
    cat "$CRON_TEMP"
    echo "$JOB_STRING"
} | crontab -

echo "✓ Added cron job: $JOB_STRING"
rm "$CRON_TEMP"
```

## only remove job

```
#!/usr/bin/env bash
#
# remove_cron.sh  —  Delete a *specific* cron entry for the current user.
# Usage:  ./remove_cron.sh "0 * * * * /usr/local/bin/backup.sh"
# ------------------------------------------------------------------------

set -euo pipefail

JOB_STRING="$1"                                  # The cron line to remove
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
BACKUP="$HOME/cron.backup.$TIMESTAMP"
TMP="$(mktemp)"

# 1. Pull the current crontab (or create an empty file if none).
if crontab -l 2>/dev/null > "$TMP"; then
    :
else
    echo "⚠️  No existing crontab for $(whoami); nothing to remove."
    rm "$TMP"
    exit 0
fi

# 2. Make a safety copy.
cp "$TMP" "$BACKUP"
echo "🗄️  Backup saved to $BACKUP"

# 3. Strip the target line (exact match, -Fx) and push back if changed.
grep -vFx "$JOB_STRING" "$TMP" > "${TMP}.new"

if cmp -s "$TMP" "${TMP}.new"; then
    echo "✓ Cron job not found; nothing changed."
    rm "$TMP" "${TMP}.new"
    exit 0
fi

crontab "${TMP}.new"
echo "🗑️  Removed cron job: $JOB_STRING"

rm "$TMP" "${TMP}.new"
```

## Sample syntax

```
echo "*/10 * * * * /home/bitra/clean_cache.sh" | crontab -
```

## Manual test

```
}
[bitroidapps@uat1 ~]$ crontab -l | grep -vFx "* * * * * /usr/bin/date >> /tmp/date.log"
[bitroidapps@uat1 ~]$ crontab -l | grep -Fx "* * * * * /usr/bin/date >> /tmp/date.log"
* * * * * /usr/bin/date >> /tmp/date.log
[bitroidapps@uat1 ~]$ crontab -l | grep -vFx "* * * * * /usr/bin/date >> /tmp/date.log"
[bitroidapps@uat1 ~]$ crontab -l
* * * * * /usr/bin/date >> /tmp/date.log
[bitroidapps@uat1 ~]$ echo "* * * * * /usr/bin/date >> /tmp/date1.log" | crontab -
[bitroidapps@uat1 ~]$ echo "* * * * * /usr/bin/date >> /tmp/date2.log" | crontab -
[bitroidapps@uat1 ~]$ echo "* * * * * /usr/bin/date >> /tmp/date3.log" | crontab -
[bitroidapps@uat1 ~]$ crontab -l | grep -Fx "* * * * * /usr/bin/date >> /tmp/date.log"
[bitroidapps@uat1 ~]$ crontab -l | grep -vFx "* * * * * /usr/bin/date >> /tmp/date.log"
* * * * * /usr/bin/date >> /tmp/date3.log
[bitroidapps@uat1 ~]$ echo "* * * * * /usr/bin/date >> /tmp/date.log" | crontab -
[bitroidapps@uat1 ~]$ crontab -l
* * * * * /usr/bin/date >> /tmp/date.log
[bitroidapps@uat1 ~]$ crontab -e
crontab: installing new crontab
[bitroidapps@uat1 ~]$ crontab -l | grep -vFx "* * * * * /usr/bin/date >> /tmp/date.log"
* * * * * /usr/bin/date >> /tmp/date2.log
* * * * * /usr/bin/date >> /tmp/date3.log
* * * * * /usr/bin/date >> /tmp/date4.log
[bitroidapps@uat1 ~]$ crontab -l | grep -vFx "* * * * * /usr/bin/date >> /tmp/date.log" | crontab -
[bitroidapps@uat1 ~]$ crontab -l
* * * * * /usr/bin/date >> /tmp/date2.log
* * * * * /usr/bin/date >> /tmp/date3.log
* * * * * /usr/bin/date >> /tmp/date4.log
[bitroidapps@uat1 ~]$
```