# Ferrotune apt repository

Signed packages of Ferrotune, a personal music player for Spotify Premium, for Debian 13 (amd64).
Not made or approved by Spotify. Spotify Soloist is not included.

```sh
sudo install -d -m 755 /etc/apt/keyrings
curl -fsSL https://nafdev01.github.io/ferrotune-apt/ferrotune.asc | sudo tee /etc/apt/keyrings/ferrotune.asc > /dev/null
curl -fsSL https://nafdev01.github.io/ferrotune-apt/ferrotune.sources | sudo tee /etc/apt/sources.list.d/ferrotune.sources > /dev/null
sudo apt update && sudo apt install ferrotune
```

Key fingerprint: `46604EA0255D3A811FEE39F9BED9498AE0BCF621`
