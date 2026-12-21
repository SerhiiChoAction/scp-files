# Secure Copy Files with SSH

Composite action to secure-copy files using scp.

## Usage Example

```yml
name: Deploy

on:
  push:
    branches: [master]

jobs:
  deploy:
    name: Deploy
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v6

      - name: Create SSH key
        uses: SerhiiChoAction/ssh-auth@v1
        with:
          host-user: ${{ secrets.HOST_USER }}
          host-ip: ${{ secrets.HOST_IP }}
          host-key: ${{ secrets.HOST_PRIVATE_SSH_KEY }}

      - name: SCP files
        uses: SerhiiChoAction/scp-files@v1
        with:
          host-user: ${{ secrets.HOST_USER }}
          host-ip: ${{ secrets.HOST_IP }}
          files:
            compose.yml:/home/${{ secrets.HOST_USER }}/registry/
            cmd/restart:/home/${{ secrets.HOST_USER }}/registry/
```
