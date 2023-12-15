## From Source

### Dependencies

First install the dependencies.

#### APT based systems (Debian/Ubuntu/Mint/etc)

```bash
sudo apt install git libcairo2-dev gcc python3-dev libgirepository1.0-dev libostree-dev fuse-overlayfs python3-venv libcap-dev autoconf
```
#### DNF based systems (Fedora/RHEL/CentOS/etc)

```bash
sudo dnf install git cairo-devel gcc python3-devel gobject-introspection-devel ostree-devel fuse-overlayfs libcap-devel autoconf cairo-gobject-devel
```

#### pacman based systems (Arch Linux/Endeavour OS/Manjaro/etc)
```bash
sudo pacman -Sy base-devel cairo git gobject-introspection-runtime python3 ostree fuse-overlayfs
```

### MaPS

Clone maps to somewhere convenient.

```bash 
git clone https://github.com/aaruni96/maps.git && cd maps
```

Setup a python venv, and install the python dependencies.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install PyGObject tomli
```

Check that MaPS works

```bash
python src/maps --list
```

## Using a Package Manager

> !!THIS IS CURRENTLY EXPERIMENTAL!!

### APT based systems

1. Add the signing key to your system

   ```bash
   sudo mkdir -pv /etc/apt/keys
   curl -SsL 'https://repo.oscar-system.org/apt-repo/pgp-key.public' | sudo tee /etc/apt/keys/maps.asc
   ```
1. Add the repo to your sources list
   ```bash
   echo "deb [signed-by=/etc/apt/keys/maps.asc] https://repo.oscar-system.org/apt-repo stable main" | sudo tee /etc/apt/sources.list.d/maps.list
   ```
1. Install maps
   ```bash
   sudo apt update && sudo apt install maps
   ```
1. Check that MaPS works
   ```bash
   maps --list
   ```
### DNF based systems

1. Add the repo to your system
   ```bash
   sudo dnf config-manager --add-repo https://repo.oscar-system.org/dnf-repo/rptu.repo
   ```

1. Install MaPS
   ```bash
   sudo dnf check-update && sudo dnf install maps
   ```

1. Check that MaPS works
   ```bash
   maps --list
   ```

### Arch based systems

1. Download the `PKGBUILD` file into a convenient directory
   ```bash
   mkdir maps && cd maps
   wget 'https://repo.oscar-system.org/arch/PKGBUILD'
   ```

1. Use `makepkg` to install
   ```bash
   makepkg -si
   ```

1. Test that MaPS works
   ```bash
   maps --list
   ```