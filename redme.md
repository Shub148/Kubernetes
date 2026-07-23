## Step 1: Create the Installation Script

Create a file named `install_kind.sh`:

```bash
vim install_kind.sh
```

Press **`i`** to enter **Insert Mode**, then paste the following script:

```bash
#!/bin/bash

[ $(uname -m) = x86_64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.32.0/kind-linux-amd64

chmod +x ./kind
sudo cp ./kind /usr/local/bin/kind

VERSION="v1.30.0"
URL="https://dl.k8s.io/release/${VERSION}/bin/linux/amd64/kubectl"
INSTALL_DIR="/usr/local/bin"

curl -LO "$URL"
chmod +x kubectl
sudo mv kubectl $INSTALL_DIR/

kubectl version --client

rm -f kubectl
rm -rf kind

echo "kind & kubectl installation complete."
```

After pasting the script:

1. Press **`Esc`**
2. Type:

```vim
:wq
```

3. Press **Enter** to save and exit.

---

## Step 2: Make the Script Executable

```bash
chmod +x install_kind.sh
```

---

## Step 3: Run the Script

```bash
./install_kind.sh
```
