## 1. Generate SSH Key (no password)

    ssh-keygen -t ed25519 -C "your_email@example.com" -N "" -f ~/.ssh/id_ed25519

Creates:
- ~/.ssh/id_ed25519 (private key)
- ~/.ssh/id_ed25519.pub (public key)

## 2. Copy Public Key to Server

    ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server-ip

Example:

    ssh-copy-id -i ~/.ssh/id_ed25519.pub marek@192.168.1.50

## 3. Test Password-less Login

    ssh user@server-ip

## 4. Manual Method (if ssh-copy-id is missing)

Show public key:

    cat ~/.ssh/id_ed25519.pub

On the server:

    mkdir -p ~/.ssh
    chmod 700 ~/.ssh
    echo "PASTE_PUBLIC_KEY_HERE" >> ~/.ssh/authorized_keys
    chmod 600 ~/.ssh/authorized_keys

## 5. Optional: Disable Password Login

Edit /etc/ssh/sshd_config:

    sudo nano /etc/ssh/sshd_config

Set:

    PasswordAuthentication no
    PubkeyAuthentication yes

Restart SSH:

    sudo systemctl restart ssh
