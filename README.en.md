# **WireGuard VPN: Client Setup for Linux**

**WireGuard** is a modern, fast, and secure VPN (Virtual Private Network) protocol with open-source code that provides a simple and efficient way to create secure network tunnels. WireGuard uses modern cryptographic algorithms such as Curve25519 for key exchange, ChaCha20 for symmetric data encryption, and Poly1305 for message authentication, making it faster and more secure compared to older VPN protocols such as OpenVPN and IPsec — two other widely used tunneling protocols.

**How it works?**

WireGuard creates a virtual network interface on the device (e.g., `wg0`), through which all data protected by the tunnel passes. Devices that want to exchange data through WireGuard use public and private keys for authentication and establishing a secure communication channel. Configuration files and keys are typically easy to transfer and can be set up manually or through tools such as **NetworkManager** for simplified connection management.

This guide will help you install, configure, manage, and fully remove WireGuard VPN on your Linux system.

This guide focuses on **setting up WireGuard VPN as a client**, meaning connecting your device to an already existing WireGuard VPN server. It assumes that you already have a configuration file (`.conf`) provided by your VPN provider or server administrator.

-----

## **0. System Update**

Before you start the installation, make sure your system is up to date and that you have superuser (sudo) privileges.

**Important note:** This guide is written for Fedora Linux, which uses the `dnf` package manager.

* If you are using **Debian, Ubuntu, Mint**, or other Debian-based distributions, replace `sudo dnf install` with `sudo apt install` and `sudo dnf remove` with `sudo apt remove`.
* For **Arch Linux, Manjaro**, use `sudo pacman -S` for installation and `sudo pacman -R` for removal.
* For **openSUSE**, use `sudo zypper install` and `sudo zypper remove`.
* Other commands related to `nmcli`, `wg-quick`, `systemctl`, `chmod`, `chown`, `mv`, `rm`, etc., are universal for most modern Linux distributions using `systemd` and `NetworkManager`.

```bash
sudo dnf update -y # For Debian/Ubuntu: sudo apt update -y
sudo dnf upgrade -y # For Debian/Ubuntu: sudo apt upgrade -y
```

-----

## **1. Installing WireGuard Tools**

First, install the necessary WireGuard utilities from Fedora repositories.

```bash
sudo dnf install wireguard-tools # For Debian/Ubuntu: sudo apt install wireguard-tools
```

-----

## **2. Configuring the Configuration File**

Move your downloaded configuration file (e.g., `vpntype.conf`) to the standard WireGuard directory and rename it to `wg0.conf`. Ensure that `vpntype.conf` is in your `~/Downloads/` folder.

```bash
sudo mv ~/Downloads/vpntype.conf /etc/wireguard/wg0.conf
```

* **Note:** The `vpntype.conf` file is provided by your VPN provider, network administrator, or generated manually on the WireGuard server.

-----

## **3. Setting File Permissions**

For **security**, it is crucial that your WireGuard configuration file (containing private keys) is accessible only by the `root user`.

```bash
sudo chmod 600 /etc/wireguard/wg0.conf
sudo chown root:root /etc/wireguard/wg0.conf
```

-----

## **4. Viewing the Configuration File Contents (Optional)**

You can view the contents of your `wg0.conf` file to ensure it's correct:

```bash
sudo cat /etc/wireguard/wg0.conf
```

* Be cautious not to share the contents of this file as it contains private keys!

-----

## **5. Managing WireGuard through NetworkManager**

**NetworkManager** is the preferred method of managing network connections on Fedora. It provides better desktop integration, more convenient management, and is typically the easiest method.

### **5.1. Importing Configuration into NetworkManager**

This command imports your `wg0.conf` into NetworkManager as a new network connection.

```bash
sudo nmcli connection import type wireguard file /etc/wireguard/wg0.conf
```

* After importing, NetworkManager typically creates a connection with the name matching the interface in your `wg0.conf` (e.g., `wg0`).

### **5.2. Connecting to WireGuard VPN**

To activate the VPN connection:

```bash
sudo nmcli connection up wg0
```

* **Important:** Replace `wg0` with the actual name of your WireGuard connection if it differs (you can check names with `nmcli connection show`).

### **5.3. Checking Connection Status**

To verify that the VPN connection is active:

```bash
nmcli connection show --active
```

* In the output, you'll see a list of all active network connections, including your WireGuard connection if it was successfully established.
* You can also check your external IP address to verify that traffic is routed through the VPN (e.g., using `curl ifconfig.me` or visiting whoer.net).

### **5.4. Disconnecting from WireGuard**

To deactivate the VPN connection:

```bash
sudo nmcli connection down wg0
```

### **5.5. Disabling Auto-Connect**

By default, NetworkManager may set the VPN to automatically start when the system boots or when connecting to a network. To disable this:

```bash
sudo nmcli connection modify wg0 autoconnect no
```

* **To enable** auto-connect again: `sudo nmcli connection modify wg0 autoconnect yes`

### **5.6. Editing Configuration in NetworkManager (Advanced)**

If you need to change the imported connection settings (e.g., change DNS servers or add peers), you can do this through the GNOME graphical interface (Settings -> Network) or through nmcli:

```bash
sudo nmcli connection edit wg0
```

* This will open an interactive editing mode in the terminal.

-----

## **6. Managing WireGuard via `wg-quick` (Alternative/Direct Method)**

**Important note:** If you've already imported the WireGuard configuration into NetworkManager (see Section 5) and are using it, it's not recommended to attempt to manage the same interface (`wg0`) via `wg-quick` simultaneously, as this may lead to conflicts. Choose one management method for this interface. This method is useful if you prefer more low-level control or if NetworkManager is causing issues.

### **6.1. Connecting to WireGuard VPN**

Activate the WireGuard interface using your `wg0.conf`:

```bash
sudo wg-quick up wg0
```

### **6.2. Checking Connection Status**

For detailed information about the WireGuard interface status:

```bash
wg show wg0
```

### **6.3. Disconnecting from WireGuard**

Deactivate the WireGuard interface:

```bash
sudo wg-quick down wg0
```

### **6.4. Automatic Start at Boot (Optional)**

To make WireGuard start automatically at each system boot (controlled by `systemd`):

```bash
sudo systemctl enable wg-quick@wg0.service
sudo systemctl start wg-quick@wg0.service
```

### **6.5. Disabling Auto-Start**

If you set up auto-start for `wg-quick@wg0.service` and want to disable it:

```bash
# Stop the running WireGuard service
sudo systemctl stop wg-quick@wg0.service

# Disable the service from starting automatically at boot
sudo systemctl disable wg-quick@wg0.service

# Check that the service is disabled from auto-start
sudo systemctl status wg-quick@wg0.service
```

-----

## **7. Complete Deactivation and Removal of WireGuard**

If you no longer need WireGuard VPN and want to remove it from your system completely.

### **7.1. Deactivating and Removing NetworkManager Connection (if used)**

First, make sure the VPN connection is inactive, then remove it from NetworkManager.

```bash
# Check the connection name
nmcli connection show --active
nmcli connection show

# Stop the connection if it is active
sudo nmcli connection down wg0

# Remove the connection from NetworkManager
sudo nmcli connection delete wg0
```

* **Important:** Replace `wg0` with your connection name if it differs.

### **7.2. Removing the Configuration File**

Delete the `wg0.conf` file from the system:

```bash
sudo rm /etc/wireguard/wg0.conf
```

### **7.3. Removing WireGuard Toolset**

Finally, remove the `wireguard-tools` package and its dependencies:

```bash
sudo dnf remove wireguard-tools # For Debian/Ubuntu: sudo apt remove wireguard-tools
```
