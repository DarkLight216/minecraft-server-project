# Multi-Tenant Bare-Metal Game Server Infrastructure

An automated, isolated game server deployed on a 64-bit ARM cluster node (Raspberry Pi 5, 16GB RAM) utilizing unique and private virtual worlds for every server.



## Architecture Highlights

- **Smart Server Scaling**: Spins up completely separate, custom server instances automatically without any resource crossover or block lag.
- **Hidden Security Shield**: Uses dynamic reverse proxy tunnels (ngrok) to completely hide my home IP address and protect the backend network from outside threats.
- **Universal Player Connections**: Runs live protocol translation layers (ViaVersion) so outside players can jump into the server using any client software version they prefer.
