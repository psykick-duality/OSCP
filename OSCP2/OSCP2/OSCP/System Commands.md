
### **Resolution Configuration**

- Add virtual display resolutions:
    
    ```bash
    xrandr --newmode "1904x2160_60.00"  352.00  1904 2056 2264 2624  2160 2163 2173 2237 -hsync +vsync
    xrandr --addmode Virtual-1 1904x2160_60.00
    xrandr --output Virtual-1 --mode 1904x2160_60.00
    ```
    
- Set keyboard layout:
    - `setxkbmap us`

---

### **Miscellaneous**

### Virtual Env Python2

```
mkdir -p /opt/venvs
python2-m virtualenv /opt/venvs/global_env
```

```
source /usr/local/bin/activate_global_env
```

#### **Virtual Environment Setup**

1. Install venv:
    
    ```bash
    sudo apt install python3-venv
    ```
    
2. Create and activate:
    
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```
    
3. Install requirements:
    
    ```bash
    pip install -r requirements.txt
    ```
    
4. Deactivate when done:
    
    ```bash
    deactivate
    ```



#### Permissions for all
```
chmod -R 777 .
```

TMUX

```
tmux -S /tmp/tmux-1000/default attach
```


### AWK Command for RPC 
```
awk -F'[][]' '{print $2}' users.txt >> users.txt
```


### Neo4j- Delete
```
MATCH (n) DETACH DELETE n;
```

192.168.146.121