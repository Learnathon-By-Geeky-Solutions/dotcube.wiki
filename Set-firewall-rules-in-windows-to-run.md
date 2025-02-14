Windows/Linux/macOS firewalls might block incoming connections.
We need to allow port 8080 in the firewall settings.

On Windows, press `Win+X`

![image](https://github.com/user-attachments/assets/be831432-6a96-483a-9ffd-59834ec471a7)

Open `Windows Terminal (Admin)`
```bash
netsh http add urlacl url="http://+:9898/" user=everyone
```
