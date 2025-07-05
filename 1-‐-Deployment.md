# Deployment

## Deployment via Containers

Bento provides a `compose.yml` file for [Docker](https://www.docker.com/) or [Podman](https://podman.io/).
To deploy the system in production mode, follow the steps below:

1. Clone the repository.

    ```bash
    git clone https://github.com/Bento-Project-SCARS/ProjectSCARS.git
    ```

2. Navigate to the repository directory.

    ```bash
    cd ./ProjectSCARS
    ```

3. Create a configuration file for production use and edit it with the proper values.

    ```bash
    cp ./CentralServer/.config.example.json ./CentralServer/config.prod.json
    notepad ./CentralServer/config.prod.json  # Or open and edit it with your preferred text editor
    ```

4. Build the images and deploy the stack.

    ```bash
    # The commands below will build the images and then run the compose stack.
    podman compose up -d --build # If you are using Podman
    docker compose up -d --build # If you are using Docker
    ```

## Deployment via Render

Bento can also be deployed on [Render](https://render.com/) and Cloudflare Workers/R2. Follow these steps:

-   Object Store Setup
    1. Login to your Cloudflare account.
    2. Create a new Cloudflare R2 API key
    3. Set `object_store` in your configuration file to the appropriate values for your Cloudflare R2 bucket. (See [Object Store Setup](3---central-server#object-store-setup))
-   PostgreSQL Database Setup
    1. Create a new Postgres Database on Render.
    2. Set `database` in your configuration file to the appropriate values for your Render database. (See [PostgreSQL Setup](3---central-server#postgresql-database))
-   Central Server Configuration
    1. In your configuration file, set `logging.file_logging_enabled` to `false` to disable file logging.
-   Central Server Deployment
    1. Create a new Web Service on Render.
    2. Select the GitHub repository `Bento-Project-SCARS/ProjectSCARS`.
    3. Select the `stable` branch for production deployment.
    4. Set `CentralServer` as the root directory.
    5. Add `CENTRAL_SERVER_CONFIG_FILE=/etc/secrets/config.json` to the environment variables.
    6. Expand "Advanced" and add a secret file with the name `config.json` and the content of your configuration file.
    7. Set "Health Check Path" to `/healthcheck`.
-   Web Client Deployment
    1. Login to your Cloudflare account in Wrangler.
    2. Run `bun run deploy` to deploy the web client to Cloudflare Workers.
