# Multi-Tenant Bare-Metal Game Server Infrastructure

An automated, isolated game server deployed on a 64-bit ARM cluster node (Raspberry Pi 5, 16GB RAM) utilizing unique and private virtual worlds for every server.



## Architecture Highlights

- **Smart Server Scaling**: Spins up completely separate, custom server instances automatically without any resource crossover or block lag.
- **Hidden Security Shield**: Uses dynamic reverse proxy tunnels (ngrok) to completely hide my home IP address and protect the backend network from outside threats.
- **Universal Player Connections**: Runs live protocol translation layers (ViaVersion) so outside players can jump into the server using any client software version they prefer.

<img width="1280" height="670" alt="Screenshot 2026-07-12 200549" src="https://github.com/user-attachments/assets/0339b06d-fffa-489a-91ab-b6c32b155f23" />

<img width="1271" height="494" alt="Screenshot 2026-07-12 200422" src="https://github.com/user-attachments/assets/2b639b0d-4b82-41b0-a9b9-050cf9ccd25b" />

<img width="1280" height="798" alt="Screenshot 2026-07-12 201243" src="https://github.com/user-attachments/assets/c379f422-3bdd-4938-9b89-73835de312a1" />
