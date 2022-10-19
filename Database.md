# Database

## First time backend setup
1. Copy contents of `sample.env` into a new file named `.env`
2. Set MySQL URL inside `DATABASE_URL=''`
    - URL format: `connector:://user:password@host:port/database`
3. Run database
4. Apply schema to database
    - Run `npx prisma migrate dev` (if using local database)
    - Run `npx prisma db push` (if using hosted database like planetscale)
5. View database contents
    - Run `npx prisma studio` (if using local database)
    - Visit localhost:3307
      - username: `root`
      - pass: `123456`
      - database: `bears-local-db`

## Methods for setting up MySQL database

**A. Docker**
- Install Docker
  - [Windows](https://docs.docker.com/desktop/install/windows-install/)
  - [Mac](https://docs.docker.com/desktop/install/mac-install/)
  - [Linux](https://docs.docker.com/desktop/install/linux-install/)
- Run `npm run db:docker:up` to start database
- Run `npm run db:docker:down` to shut down database

**B. PlanetScale**
- [Setup account](https://planetscale.com/docs/onboarding/create-an-account)
- Create database
- Click Connect
<details>
  <summary>Copy `DATABASE_URL` and paste it into your `.env` file</summary>

  
  ![image](https://user-images.githubusercontent.com/14286113/195624867-f4753361-5f03-43c6-bd7e-00ef74bf3352.png)
</details>

**C. Local MySQL Installation**
- Refer to [guide](https://dev.mysql.com/doc/mysql-installation-excerpt/5.7/en/)

## Applying changes to database schema

- Run `npx prisma migrate dev` (*Local database*)
  -  *Planetscale*: run `npx prisma db push`
    - Create a deploy request to merge changes into your `main` db branch (see [link](https://planetscale.com/docs/tutorials/prisma-quickstart#deploy-development-branch-to-production))
- Run `npx prisma studio` to confirm the changes to the schema have been applied to the database