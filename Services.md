# Services

## Java Applications

The following example demonstrates how to configure a Java application as a service on nixos-server.
This is useful for running Java applications as system services, such as web servers, without needing to manually manage the process.

```nix
{ config, pkgs, ... }:

{
  imports = [
    # Adjust accordingly to point to the correct file of this repository
    ../services/java-application.nix
  ];

  # Enable and configure the Java Application.
  services.javaApplication = {
    enable = true;
    jarPath = "/opt/myapp/myapp.jar";       # Change to the actual location of your JAR.
    user = "some-app";                      # Customize if desired.
    workingDirectory = "/var/lib/someapp";  # Adjust as needed.
    port = 8080;                            # Port to be allowed in the firewall.
    # Optionally override the default Java package if you wish:
    # javaPackage = pkgs.openjdk17;
  };

  # (Optional) If your JAR file isn’t already at the desired location,
  # you can usse home-manager to copy it to a desired location.
  home.file = {
    app = {
      # Adjust accordingly to point to the correct file of this repository
      source = ../dots/some.jar;
      target = "/opt/myapp/myapp.jar";
    };
  };
}
```

As this example uses home manager to copy the jar file to the desired location, you need to create this file in `home` and add an inport in `home/default.nix`
