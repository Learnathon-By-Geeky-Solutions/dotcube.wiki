Windows/Linux/macOS firewalls might block incoming connections.
We need to allow port 8080 in the firewall settings.
On Windows, run:
```bash
netsh advfirewall firewall add rule name="Allow8080" dir=in action=allow protocol=TCP localport=8080
```
Run `ipconfig` (Windows) or `ifconfig` / `ip a` (Linux/macOS) to confirm local network IP.

Run as Administrator (Windows)
On Windows, HttpListener requires admin privileges unless you explicitly grant permission.
Register the URL prefix to avoid permission issues:
```bash
netsh http add urlacl url=http://192.168.100.105:8080/ user=Everyone
```