# Minecraft Server with Podman Compose

This project runs a Minecraft server using Podman Compose.
It's a simple and easy way to get a Minecraft server running on your machine.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

- [Podman](https://podman.io/getting-started/installation)
- [Podman Compose](https://github.com/containers/podman-compose)

## How to Start the Server

1.  **Clone this repository:**

    ```bash
    git clone https://github.com/Cyclenerd/minecraft-podman.git
    cd minecraft-podman
    ```

2.  **Edit the `podman-compose.yml` file:**

    Before starting the server, you should edit the `podman-compose.yml` file to configure your server settings. You can change the server name, whitelist players, and set other options in this file.

3.  **Start the server:**

    To start the Minecraft server, run the following command:

    ```bash
    podman-compose up -d
    ```

    This command will download the Minecraft server image (if it's not already downloaded) and start the server in the background (`-d` flag).

## How to Manage the Server

### Check the Server Status

To see the status of your running containers, use this command:

```bash
podman-compose ps
```

### Stop the Server

To stop the Minecraft server, run:

```bash
podman-compose stop
```

### Start the Server Again

To start the server again after it has been stopped, run:

```bash
podman-compose start
```

### View Server Logs

To view the server logs in real-time, use this command:

```bash
podman-compose logs --follow
```

### Stop and Remove the Server

To stop and remove the server container, run:

```bash
podman-compose down
```

This will stop the server and remove the container. Your world data will be preserved in the `data` directory.

### Access the Server Console

You can access the server console using `rcon-cli`:

```bash
podman exec -i minecraft-podman_minecraft_1 rcon-cli
```

## How to Connect to the Server

Once the server is running, you can connect to it from your Minecraft client.

1.  Launch Minecraft.
2.  Click on "Multiplayer".
3.  Click on "Add Server".
4.  Enter a server name (e.g., "My Podman Server").
5.  For the server address, enter `localhost`.
6.  Click "Done" and join the server.

## Configuration

The server is configured using the `podman-compose.yml` file. You can edit this file to change server properties like the server name, game mode, difficulty, and more.

For a full list of available environment variables, see the [docker-minecraft-server documentation](https://docker-minecraft-server.readthedocs.io/en/latest/variables/).

## Directory Structure

-   `podman-compose.yml`: The configuration file for Podman Compose.
-   `data/`: This directory stores all the Minecraft server data, including your world, player data, and server configuration.
-   `server-icon.png`: The icon for the server.
-   `README.md`: This file.
