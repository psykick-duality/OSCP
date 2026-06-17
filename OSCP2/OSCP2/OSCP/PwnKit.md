```
which pkexec
ls -la $(which pkexec)

```

✅ Output should show something like:

```
rwsr-xr-x 1 root root 123456 Jan 25 2022 /usr/bin/pkexec
```

- `rws` — that `s` = setuid, which means it runs as root
    
- Owned by `root`

```
pkexec --version
```

```
./PwnKit
```

