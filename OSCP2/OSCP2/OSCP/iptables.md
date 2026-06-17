### 🔍 **What is iptables Doing Here?**

You’re not just scanning — you’re also **measuring** how much data (packets/bytes) your scan is sending.

```q
sudo iptables -I INPUT 1 -s 192.168.50.149 -j ACCEPT 
sudo iptables -I OUTPUT 1 -d 192.168.50.149 -j ACCEPT 
sudo iptables -Z
```

Let’s break this down:

|Command|What it does|
|---|---|
|`-I INPUT 1`|Insert a rule at the top of the **inbound** rules|
|`-I OUTPUT 1`|Insert a rule at the top of the **outbound** rules|
|`-s`|Match traffic coming **from** a specific IP|
|`-d`|Match traffic going **to** a specific IP|
|`-j ACCEPT`|Allow the traffic|
|`-Z`|Reset packet/byte counters (start fresh)|

So in short: you're telling your firewall to **allow and monitor** traffic to/from IP `192.168.50.149`, and reset counters so you can measure what the scan sends.