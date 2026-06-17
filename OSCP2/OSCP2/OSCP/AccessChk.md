Use `accesschk` to Scan Write Access System-Wide

If you can upload **`accesschk.exe`** (from Sysinternals), use:

```cmd
accesschk64.exe -uws CBum * -accepteula
```

* This checks for **write permission** for `CBum` on all objects in the current folder and subfolders.
    
* You can run this at `C:\` level:
    
    ```cmd
    accesschk64.exe -uws CBum C:\ -accepteula
    ```
    


It's very noisy, but **thorough**.

* * *