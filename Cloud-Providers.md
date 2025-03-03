# Prepaid-Host Setup

> [!NOTE]
> This guide is the prepaid-host cloud provider.
> It uses the `nixos-full` iso file to install the system.
> As an example, the ip will be `80.75.218.8` and the interface will be `ens18`.

## Setup

1. Mount the `nixos-full` iso file and Restart the VM.
2. You will not have internet access, so you need to configure the network. This can be done through VNC with the following commands:

```bash
# Disable interface "ens18"
sudo ip link set ens18 down
# Remove the current IP address
sudo ip addr flush dev ens18
# Add the new IP address
sudo ip addr add 80.75.218.8/24 dev ens18
# Enable the interface
sudo ip link set ens18 up
# Add the default route
sudo ip route flush default
# Add the new default route
sudo ip route add default via 80.75.218.1 dev ens18

# Add the DNS servers
echo "nameserver 1.1.1.1" | sudo tee -a /etc/resolv.conf
echo "nameserver 1.0.0.1" | sudo tee -a /etc/resolv.conf
```

```bash
# Wait a few seconds and execute the commands from clipboard using ydotool
sleep 6; ydotool type "$(echo wl-paste)"
```

3. Afterward, you can continue with the installation process.

### Enable SSH

After the installation, you will need to enable SSH.
This can be done by adding the following to the `configuration.nix`:

```nix
sudo nano /etc/nixos/configuration.nix
```

```diff
...

# Enable the OpenSSH daemon.
+ services.openssh.enable = true;

# Open ports in the firewall.
+ networking.firewall.allowedTCPPorts = [ 22 ];

...
```

### Enable internet access

Still inside the `configuration.nix`, you need to enable internet access.
Alternatively, you can use the previous commands as a temporary solution.

```nix
  networking = {
    defaultGateway = {
        address = "80.75.218.1";
        interface = "ens18";
    };

    interfaces.ens18 = {
        useDHCP = false;

        ipv4 = {
            addresses = [
                {
                    address = "80.75.218.8";
                    prefixLength = 24;
                }
            ];

            routes = [
                {
                    address = "0.0.0.0";
                    prefixLength = 0;
                    via = "80.75.218.1";
                }
            ];
        };
    };
  };
```

### Upload a local nix flake to the server

```bash
scp -o StrictHostKeyChecking=no -r . daniel@80.75.218.8:~/nixos
```

In case of `nixos-server`, you need to replace the hardware configuration.
Afterward, you can build the system with the following command:

```bash
# Use system specific hardware configuration
sudo cp /etc/nixos/hardware-configuration.nix ./hosts/sirius/hardware-configuration.nix

# Build the system
sudo nixos-rebuild switch --flake ~/nixos#sirius
```
