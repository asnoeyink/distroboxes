podman build -t local/reaper:latest

distrobox create --name reaper --image reaper:latest --home "$HOME/.local/share/distrobox/reaper-home/"
