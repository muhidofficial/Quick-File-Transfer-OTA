[README.txt](https://github.com/user-attachments/files/36855596/README.txt)
Local Wi-Fi File Transfer Server
================================

What it is
- A small local web server to transfer files between devices on the same Wi-Fi.
- Open the page in a browser (phone/other PC) to UPLOAD files to this PC, or DOWNLOAD files from this PC.

How to run (Windows)
1. Double-click start-server.bat  (or run: python server.py)
2. It will print a "On Wi-Fi" URL like: http://192.168.x.x:8000/
3. Open that URL on your phone/other device connected to the SAME Wi-Fi.

Sharing files
- Put files you want to share into the "shared" folder (or upload them via the web page).
- Uploads from other devices are saved into "shared" too.

Notes / security
- Anyone on the same Wi-Fi network who can open the URL can upload/download files. Only run it on a trusted network.
- Stop the server with Ctrl+C in the server window.
- If another device can't connect, allow Python through Windows Firewall when prompted (Private network), or temporarily allow port 8000.
- Default port is 8000. To change: python server.py --port 9000

Files
- server.py           -> the server
- start-server.bat    -> easy launcher
- shared/             -> the shared/upload folder
