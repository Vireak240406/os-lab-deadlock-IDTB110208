# OS Lab - Deadlock
**Student:** g11-oun-vireak  
**Server:** cbsecg11-cadtos

---

## Screenshot 1 - Drives Mounted
![screenshot1](screenshots/screenshot1.png)

Both vault_alpha and vault_beta are successfully mounted as loopback devices (loop97 and loop100).

---

## Screenshot 2 - Scripts Created
![screenshot2](screenshots/screenshot2.png)

Both sync_up and sync_down scripts are created and marked executable (-rwxrwxr-x).

---

## Screenshot 3 - Deadlock Triggered
![screenshot3](screenshots/screenshot3.png)

sync_up locked Alpha (fd 200) and waited for Beta (fd 201). sync_down locked Beta (fd 201) and waited for Alpha (fd 200). Neither could continue — this is a Circular Wait deadlock.

---

## Screenshot 4 - Stuck Processes
![screenshot4](screenshots/screenshot4.png)

ps aux shows both sync_up and sync_down processes stuck in sleeping state (S), confirming the deadlock.

---

## Screenshot 5 - Cross-User Deadlock
![screenshot5](screenshots/screenshot5.png)

Both user accounts (g11-oun-vireak and g11-sary-farit) are frozen waiting for each other's lock. This simulates a distributed denial of service — two servers completely halted by circular dependency.

---

## Screenshot 6 - Deadlock Fixed
![screenshot6](screenshots/screenshot6.png)

By enforcing global resource ordering (Alpha before Beta always), the Circular Wait condition is broken. Both scripts now finish safely and sequentially.

---

## Screenshot 7 - Timeout Recovery
![screenshot7](screenshots/screenshot7.png)

Instead of freezing forever, sync_timeout waited 5 seconds and gracefully aborted. This keeps the server healthy and responsive.

---

## Screenshot 8 - Clean Teardown
![screenshot8](screenshots/screenshot8.png)

After running teardown, both loopback devices are fully unmounted and released. Proper teardown prevents corrupted file systems and orphaned kernel resources.
