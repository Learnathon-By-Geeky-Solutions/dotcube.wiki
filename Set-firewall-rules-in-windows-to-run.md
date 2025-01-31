Windows/Linux/macOS firewalls might block incoming connections.
We need to allow port 8080 in the firewall settings.

On Windows, press `Win+X`

![image](https://github.com/user-attachments/assets/be831432-6a96-483a-9ffd-59834ec471a7)

Open `Windows Terminal (Admin)`
```bash
netsh advfirewall firewall add rule name="Allow9898" dir=in action=allow protocol=TCP localport=9898
```
Run `ipconfig` (Windows) or `ifconfig` / `ip a` (Linux/macOS) to confirm local network IP.

Run as Administrator (Windows)
On Windows, HttpListener requires admin privileges unless you explicitly grant permission.
Register the URL prefix to avoid permission issues:
```bash
netsh http add urlacl url=http://192.168.1.106:9898/ user=Everyone
```