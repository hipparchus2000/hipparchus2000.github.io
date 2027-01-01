# LenaOS Team apt repository

Signed apt repository for Debian/Ubuntu. Instructions:
https://hipparchus2000.github.io/linux/

```sh
sudo install -d -m 0755 /usr/share/keyrings
curl -fsSL https://hipparchus2000.github.io/apt/lenaos-archive-keyring.asc \
  | sudo gpg --dearmor -o /usr/share/keyrings/lenaos-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/lenaos-archive-keyring.gpg] https://hipparchus2000.github.io/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/lenaos.list
sudo apt update
sudo apt install lenaoffice docrag lenabase lenabrowser
```

Updates then arrive automatically with `apt upgrade`.
Signing key fingerprint: AE6E 9A23 C176 5BA3 5D23 C43E 1719 EB21 0636 8521
