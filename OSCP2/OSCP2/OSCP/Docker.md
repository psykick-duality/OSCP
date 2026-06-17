## Python 3.10
```
docker run -it --rm -v "$PWD":/app -w /app python:3.10 bash
```

### ✅ **Quick Docker Command (One-Liner)**

```bash
docker run -it --rm -v "$PWD":/app -w /app python:2.7 bash
```


This does the following:

- `-it`: interactive terminal
    
- `--rm`: deletes the container after exit
    
- `-v "$PWD":/app`: mounts your current folder into `/app` inside the container
    
- `-w /app`: sets working directory
    
- `python:2.7`: pulls and runs the official Python 2.7 image
    
- `bash`: starts a shell
    

---

### 🐍 Once Inside:

You’ll be in a Python 2.7 environment inside the container. From there you can:

```
python 44976.py
```


If you need `requests` (probably), install it:

```
pip install requests
```


> Note: No need to install `2to3` here — just run Python 2 scripts directly.

## Python 3.11
```
docker run -it --rm -v $PWD:/app python:3.11 bash
```

```
cd /app
python -m lib2to3 44976.py
```

### ✅ Fix: Overwrite the File with the Refactored Output

When you ran:

```
python -m lib2to3 44976.py
```

That **did not overwrite** the file — it just showed you the changes. You need to apply them explicitly with `-w`:
```
python -m lib2to3 -w 44976.py
```

This tells `lib2to3` to write the changes **in-place**.