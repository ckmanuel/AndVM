# AndVM Magisk/Zygisk fix

GSI ROM: https://github.com/MisterZtr/LineageOS_gsi

Run the blocks in order in Termux. Root must already work.

## Reset Magisk bootloop counter

```sh
su -c '
echo "========== RESET BOOTLOOP =========="
magisk --sqlite "UPDATE settings SET value=0 WHERE key='\''bootloop'\'';"
magisk --sqlite "SELECT key,value FROM settings WHERE key='\''bootloop'\'';"
'
```

## Repair unlabeled SELinux files

```sh
su -c '
OUT=/sdcard/Download/selinux-repair-report.txt

{
  echo "========== BEFORE REPAIR =========="
  ls -lZ /system/etc/init/hw/init.rc
  ls -lZRa /data/adb | grep -E ":unlabeled:|^/"

  echo
  echo "========== REPAIR UNLABELED ONLY =========="
  find /data/adb -context "u:object_r:unlabeled:s0" -exec restorecon -v {} \;
  if ls -Z /system/etc/init/hw/init.rc | grep -q ":unlabeled:"; then
    restorecon -v /system/etc/init/hw/init.rc
    echo "init.rc repair exit code: $?"
  fi

  echo
  echo "========== AFTER REPAIR =========="
  ls -lZ /system/etc/init/hw/init.rc
  ls -lZRa /data/adb | grep -E ":unlabeled:|^/"
} > "$OUT" 2>&1

cat "$OUT"
'
```

## Install the AndVM boot-complete workaround

```sh
su -c 'mkdir -p /data/adb/service.d && cat > /data/adb/service.d/99-andvm-boot-complete.sh <<'"'"'EOF'"'"'
#!/system/bin/sh

LOG=/data/adb/andvm-boot-complete.log

{
    echo "========== ANDVM BOOT-COMPLETE =========="
    date

    COUNT=0
    while [ "$(getprop sys.boot_completed)" != "1" ] && [ "$COUNT" -lt 150 ]; do
        sleep 2
        COUNT=$((COUNT + 1))
    done

    if [ "$(getprop sys.boot_completed)" != "1" ]; then
        echo "ERROR: Android boot did not complete in time."
        exit 1
    fi

    echo "Android boot completed."
    echo "Invoking AndVM boot-complete handler..."

    /init --umk-magisk-stage boot-complete
    RESULT=$?

    echo "Handler exit code: $RESULT"
    echo "Magisk settings:"
    magisk --sqlite "SELECT key,value FROM settings WHERE key IN ('\''bootloop'\'','\''zygisk'\'');"
    echo "========================================="
} >> "$LOG" 2>&1
EOF
chmod 755 /data/adb/service.d/99-andvm-boot-complete.sh'
```

## Enable Zygisk

```sh
su -c '
OUT=/sdcard/Download/zygisk-enable-result.txt

{
  echo "========== ZYGISK ENABLE TEST =========="
  date

  echo
  echo "========== ENABLING ZYGISK =========="
  magisk --sqlite "UPDATE settings SET value=1 WHERE key='\''zygisk'\'';"
  echo "Update exit code: $?"

  echo
  echo "========== MAGISK SETTINGS =========="
  magisk --sqlite "SELECT key,value FROM settings WHERE key IN ('\''bootloop'\'','\''zygisk'\'');"

  echo
  echo "========== END =========="
} > "$OUT" 2>&1

echo "SAVED TO: $OUT"
cat "$OUT"
'
```

## Reboot

Restart the VM at least four times. Then run the check below.

## Boot history and verification report

```sh
su -c '
OUT=/sdcard/Download/magisk-boot-history.txt

{
  echo
  echo "========================================"
  echo "CHECK TIME: $(date)"
  echo "BOOT COMPLETED: $(getprop sys.boot_completed)"

  echo
  echo "========== MAGISK SETTINGS =========="
  magisk --sqlite "SELECT key,value FROM settings WHERE key IN ('\''bootloop'\'','\''zygisk'\'');"

  echo
  echo "========== WORKAROUND SCRIPT =========="
  ls -l /data/adb/service.d/99-andvm-boot-complete.sh

  echo
  echo "========== WORKAROUND LOG =========="
  tail -n 20 /data/adb/andvm-boot-complete.log

  echo
  echo "========== MAGISK LOG =========="
  tail -n 25 /cache/magisk.log

  echo
  echo "========== END OF TEST =========="
} >> "$OUT" 2>&1

echo "========== COMPLETE BOOT HISTORY =========="
echo "SAVED TO: $OUT"
cat "$OUT"
'
```
