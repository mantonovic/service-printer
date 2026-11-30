# Add a Samba (Windows) Printer in CUPS

This document describes how to add a printer shared by a Windows or Samba server to CUPS. The procedure uses the CUPS web interface at `http://localhost:631/admin`.

## Scope and Assumptions

- The CUPS host runs Debian or Ubuntu.
- The printer is shared by a Windows or Samba server (SMB protocol).
- The printer driver is a vendor `.deb` package. The CUPS driver list does not include the printer model.

## Prerequisites

- A user account in the `lpadmin` group, or `root` access.
- The name or IP address of the print server.
- The share name of the printer on the print server.
- A user account on the print server with print permission, if the share requires authentication.
- The vendor driver package (`.deb`) for the CUPS host architecture.

## 1. Install the SMB Backend

CUPS uses the `smb` backend to print to SMB shares. On Debian and Ubuntu, the `smbclient` package provides this backend.

```bash
sudo apt install smbclient
```

Verify that the print server publishes the printer share:

```bash
smbclient -L //<server> -U <user>
```

The output MUST list the printer share with the type `Printer`.

## 2. Install the Printer Driver

1. Check the architecture of the CUPS host and of the package (see [Package Architecture](#package-architecture)).

   ```bash
   dpkg --print-architecture
   dpkg --print-foreign-architectures
   dpkg -I <driver_package>.deb | grep Architecture
   ```

2. Copy the package to `/tmp`. The `_apt` user cannot read files in a home directory. If the package stays in a home directory, `apt` shows the note `Download is performed unsandboxed as root`. The installation still works.

   ```bash
   cp <driver_package>.deb /tmp/
   ```

3. Install the package with `apt`. Do not use `dpkg -i`: `dpkg` does not install the dependencies.

   ```bash
   sudo apt install /tmp/<driver_package>.deb
   ```

4. Restart CUPS. The restart makes sure that CUPS loads the new filters and backends.

   ```bash
   sudo systemctl restart cups
   ```

5. Verify that the package is installed and the driver is available:

   ```bash
   dpkg -l <package_name>
   lpinfo -m | grep -i <model>
   ```

   The first column of the `dpkg -l` output MUST be `ii`.

If `lpinfo -m` returns no result, the package does not install a PPD file in a CUPS driver directory. List the installed files with `dpkg -L <package_name>` and refer to the vendor documentation.

The warning `lpadmin: Printer drivers are deprecated and will stop working in a future version of CUPS` is not an error. CUPS 2.4 and later show it for every PPD driver. The driver works.

### Package Architecture

Some vendor drivers are 32-bit packages (`i386`), also on 64-bit hosts (`amd64`). Example: the Brother `hll3210cwpdrv` package.

- If the package architecture is the same as the host architecture, or is `all`, no action is necessary.
- If the package architecture is `i386` and the host architecture is `amd64`, the host MUST have the `i386` architecture enabled. Otherwise `dpkg` stops with this error:

  ```
  package architecture (i386) does not match system (amd64)
  ```

Enable the `i386` architecture, then install the package with `apt`. `apt` installs the 32-bit libraries that the driver needs (for example `libc6:i386`).

```bash
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install /tmp/<driver_package>.deb
```

Rules:

- You MUST NOT use `dpkg -i --force-architecture`. The package installs, but its 32-bit filters do not start without the `i386` libraries, and the print jobs fail.
- Two hosts with the same main architecture can have different foreign architectures. Do not assume that a package that installs on one host also installs on another host. Check `dpkg --print-foreign-architectures` on each host.

### Queues Created by the Driver Package

The installation script of some packages creates a print queue automatically. Example: the Brother `hll3210cwpdrv` package creates the queue `HLL3210CW` with the URI `usb://dev/usb/lp0`.

If the printer is not connected by USB, this queue does not print. Do one of these actions:

- Change the URI of the queue to the Samba URI and keep the driver:

  ```bash
  sudo lpadmin -p <queue_name> -v smb://<server>/<share>
  ```

- Delete the queue and add the printer as described in [step 3](#3-add-the-printer-in-the-web-interface):

  ```bash
  sudo lpadmin -x <queue_name>
  ```

List the existing queues and their URIs with `lpstat -v`.

## 3. Add the Printer in the Web Interface

1. Open `http://localhost:631/admin` in a browser on the CUPS host.
2. Click **Add Printer**.
3. Log in with a user of the `lpadmin` group, or with `root`.
4. In **Other Network Printers**, select **Windows Printer via SAMBA** and click **Continue**.
5. Enter the connection URI in the **Connection** field (see [Connection URI Format](#connection-uri-format)) and click **Continue**.
6. Enter the printer data:
   - **Name**: queue name. Do not use spaces.
   - **Description**: human-readable name.
   - **Location**: physical location of the printer.
   - **Share This Printer**: select only if other hosts print through this CUPS host.
7. Click **Continue**.
8. Select the printer manufacturer, then the model installed in step 2. Click **Add Printer**.
9. Set the default options (paper size, duplex) and click **Set Default Options**.
10. Print a test page: **Printers** → `<name>` → **Maintenance** → **Print Test Page**.

## Connection URI Format

```
smb://[workgroup/][user[:password]@]<server>[:port]/<share>
```

| Part | Description | Example |
|---|---|---|
| `workgroup` | Windows domain or workgroup. Optional. | `TDM` |
| `user` | User on the print server. Optional. | `print_user` |
| `password` | Password of `user`. Optional. | — |
| `server` | Name or IP address of the print server. | `printsrv` or `192.168.1.20` |
| `port` | SMB port. Optional. The default is `445`. | `445` |
| `share` | Share name of the printer. | `HP_Office` |

Examples:

```
smb://printsrv/HP_Office
smb://print_user@printsrv/HP_Office
smb://TDM/print_user@printsrv/HP_Office
```

Rules:

- Use the share name, not the printer display name on Windows.
- Encode special characters in `user` and `password` as percent-encoding. For example, `@` becomes `%40`.
- The print server SHOULD have a static IP address or a DHCP reservation. If the address changes, the queue stops working.

### Credentials

A password in the URI is stored in clear text in `/etc/cups/printers.conf`.

- You SHOULD NOT write a password in the URI.
- If you must write a password in the URI, use a dedicated account with print permission only.
- As an alternative, add the URI without a password and configure CUPS to request the credentials:

  ```bash
  sudo lpadmin -p <name> -o auth-info-required=username,password
  ```

## Change the Driver of an Existing Queue

You do not have to delete the queue to change the driver.

1. Open **Printers** → `<name>`.
2. Select **Administration** → **Modify Printer**.
3. Keep the connection URI and select the new driver.

## Remote Administration

By default, the web interface accepts administration requests only from `localhost`. To use the interface from another host, enable remote administration on the CUPS host:

```bash
sudo cupsctl --remote-admin
```

Then open `http://<cups_host>:631/admin`.

## Troubleshooting

| Symptom | Check |
|---|---|
| **Windows Printer via SAMBA** is not in the list | Install `smbclient` and restart CUPS. |
| The printer model is not in the driver list | Run `lpinfo -m \| grep -i <model>`. Repeat [step 2](#2-install-the-printer-driver). |
| `dpkg` shows `package architecture (i386) does not match system (amd64)` | Enable the `i386` architecture. See [Package Architecture](#package-architecture). |
| After the driver installation, a queue with a `usb://` URI exists | The driver package created it. See [Queues Created by the Driver Package](#queues-created-by-the-driver-package). |
| The job stays in the queue with an authentication error | Check the user, the password and the workgroup. Test with `smbclient -L //<server> -U <user>`. |
| The job fails without a clear message | Read `/var/log/cups/error_log`. Enable detailed logs with `sudo cupsctl --debug-logging`. |

## References

- CUPS documentation: <https://www.cups.org/doc/>
- `smbspool` manual page: `man smbspool`
- `lpadmin` manual page: `man lpadmin`