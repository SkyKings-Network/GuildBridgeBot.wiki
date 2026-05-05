## Installation and Usage

### Initial Setup

Follow these instructions to start a new bridge bot instance:

1. **Install Docker:** [Instructions Here](https://docs.docker.com/engine/install/#installation-procedures-for-supported-platforms)

2. **Copy the Docker Compose File:**
    ```bash
    curl https://raw.githubusercontent.com/SkyKings-Network/GuildBridgeBot/refs/heads/main/compose.yml > compose.yml
    ```

3. **Update the settings for your compose file as needed:**
    ```bash
    nano compose.yml
    ```
   
4. **Start the Bot:**
    ```bash
    docker compose -f compose.yml up -d
    ```
   
If you are running the bot for the first time, you will need to log in with a Minecraft account.
To do this, check the logs of the bot container to get the link to log in:
```bash
docker compose logs -n 50
```

### Running multiple bridge bots
To run multiple bridge bots, you will need to add on to your docker compose file.
Each bot will need its own service definition.

1. **Open your compose file:**
    ```bash
    nano compose.yml
    ```
   
2. **Add a new service for each additional bot:**
    ```yaml
    bot2:
        image: skykingsnetwork/guildbridgebot:latest
        container_name: guildbridgebot2
        restart: unless-stopped
        environment:
          - BRIDGE_USE_ENV_CONFIG=true
          - BRIDGE_ACCOUNT_EMAIL=
          - BRIDGE_DISCORD_TOKEN=
          - BRIDGE_DISCORD_CHANNEL=
    ```
   
3. **Update the environment variables for each bot accordingly.**
4. **Save and exit the file.**
5. **Restart the docker compose setup:**
    ```bash
    docker compose -f compose.yml up -d
    ```

### Configuration

The bot can be configured using environment variables. For all options, see [`config.md`](./config.md).

### Updating the Bot
To update the bot to the latest version, run the following commands:
```bash
docker compose -f compose.yml pull
docker compose -f compose.yml up -d
```