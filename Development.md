This repository contains a [turbo repo](https://turbo.build/repo) with the following applications and packages:

#### Applications
-   [`apps/backend`](./apps/backend): the backend server using express
-   [`apps/web`](./apps/web): frontend [svelte-kit](https://kit.svelte.dev/) application

#### Packages
-   [`packages/ui`](./packages/ui): a svelte component library shared with frontend applications
-   [`packages/types`](./packages/types): typescript definitions for backend and frontend applications
-   [`packages/utils`](./packages/utils): helper functions for backend and frontend applications

### Requirements

-   [node.js](https://nodejs.org/en/)
-   [docker](https://www.docker.com/)
-   [pnpm](https://pnpm.io/) (install via `npm install -g pnpm` if not already installed)

### Setup

1. Copy the `.env.example` file to `.env.dev` and change the default credentials

    - ```bash
      cp .env.example .env.dev
      ```

2. Start the development database

    - ```bash
      docker compose -f dev-docker-compose.yml up -d
      ```

3. Install dependencies

    - ```bash
        pnpm install
      ```

4. Generate and push the database

    - ```bash
      pnpm db:generate && pnpm db:push
      ```

5. Start the development server

    - ```bash
      pnpm dev
      ```
