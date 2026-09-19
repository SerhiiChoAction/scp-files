# Secure Copy Files with SSH

Forgejo composite action to secure-copy files using scp.

## Usage Example

```yml
name: Deploy
enable-email-notifications: true

on:
  push:
    branches: [master]

jobs:
  deploy:
    name: Deploy
    runs-on: debian13-podman

    steps:
      - name: Checkout
        uses: actions/checkout@v6

      - name: Create SSH key
        uses: https://codeberg.org/act/ssh-auth@v1
        with:
          host-user: ${{ secrets.HOST_USER }}
          host-ip: ${{ secrets.HOST_IP }}
          host-key: ${{ secrets.HOST_PRIVATE_SSH_KEY }}

      - name: SCP files
        uses: https://codeberg.org/act/scp-files@master
        with:
          host-user: ${{ secrets.HOST_USER }}
          host-ip: ${{ secrets.HOST_IP }}
          files:
            compose.yml:/home/${{ secrets.HOST_USER }}/registry/
            cmd/restart:/home/${{ secrets.HOST_USER }}/registry/
```
