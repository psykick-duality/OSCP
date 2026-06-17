## 🧠 **When to Edit `/etc/hosts` in OSCP Machines**

### ✅ **Add to `/etc/hosts` when:**

1. **A virtual hostname is required to access a web app**
    
    - E.g., a website doesn’t load or redirects to `http://internal.corp.local`
        
    - You see a domain in the page source, cookies, redirects, or JavaScript.
        
2. **You're given a domain name in the challenge or enumeration**
    
    - You see names like `mountaindesserts.com`, `intranet.megacorp.htb`, etc.
        
    - Add an entry so your browser and tools resolve it locally.
        
3. **SSL certificates or cookies depend on a domain**
    
    - Sometimes, `localhost` or the IP won’t work due to domain-bound restrictions.