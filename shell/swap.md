# Linux Swap File

Add disk-backed swap so a low-memory server is less likely to kill processes
when RAM runs out. Run every step in the same terminal, since they share the
variables below.

## Set the values

```bash
SWAP_FILE=/swapfile   # must be a new path; an existing file is overwritten
SWAP_SIZE=2G          # e.g. 512M, 2G, 4G
SWAPPINESS=10         # lower = prefer RAM; the usual default is 60
```

## Check the current state

Shows any existing swap and the free disk space.

```bash
swapon --show
df -h /
```

## Create and enable

```bash
sudo fallocate -l "$SWAP_SIZE" "$SWAP_FILE"  # reserve the disk space
sudo chmod 600 "$SWAP_FILE"                  # root only: swap can hold secrets from memory
sudo mkswap "$SWAP_FILE"                     # format the file as swap
sudo swapon "$SWAP_FILE"                     # start using it now
```

If `swapon` reports holes in the file, the filesystem doesn't support
`fallocate` for swap. Delete the file and create it with `dd` instead
(`count` is the size in MiB), then continue from `chmod`:

```bash
sudo rm "$SWAP_FILE"
sudo dd if=/dev/zero of="$SWAP_FILE" bs=1M count=2048 status=progress
```

## Keep after reboot

Run once: each run appends another line to `/etc/fstab`.

```bash
echo "$SWAP_FILE none swap sw 0 0" | sudo tee -a /etc/fstab
```

`tee -a` appends. Without `-a` it would erase `/etc/fstab`.

## Prefer RAM over swap

Saves the setting, then reloads all sysctl config so it applies now.

```bash
echo "vm.swappiness=$SWAPPINESS" | sudo tee /etc/sysctl.d/99-swap.conf
sudo sysctl --system
```

## Verify

```bash
free -m                      # 2G shows as about 2047 MB of swap
cat /proc/sys/vm/swappiness  # should match SWAPPINESS
```

## Remove

Deletes the swap file and its settings. Swapped data moves back to RAM, so
check that enough is free first. Set `SWAP_FILE` again if this is a new terminal.

```bash
sudo swapoff "$SWAP_FILE"
sudo sed -i.bak "\|^$SWAP_FILE |d" /etc/fstab  # backup: /etc/fstab.bak
sudo rm "$SWAP_FILE" /etc/sysctl.d/99-swap.conf
```

Swappiness returns to its default after a reboot.

## WSL

Don't use a swap file inside WSL 2. Set `swap=2GB` under `[wsl2]` in
`%UserProfile%\.wslconfig` on Windows, then run `wsl --shutdown`.
