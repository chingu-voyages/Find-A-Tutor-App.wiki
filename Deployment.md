# Deploying App

## Requirements
- GitHub Repo Access
- PlanetScale DB access
  - or some alternative online hosted MySQL database
- Render.com account

## General Steps
- Create an account on render.com 
- Press `New` and create web service
- Connect your repository
![image](https://user-images.githubusercontent.com/14286113/197523145-d6412b7a-4e64-4aab-bc2a-8209263c5b53.png)
- Fill out form fields
  - For `Build & Deploy`, follow this configuration:
  ![image](https://user-images.githubusercontent.com/14286113/197523432-caa6f153-9348-4608-8aed-440728e9b478.png)
- If the health check option presents itself, put `/api` or the health check route if we have it
  - if health check is not prompted, then go to settings and set it there:
  ![image](https://user-images.githubusercontent.com/14286113/197523759-ab591d81-6e8a-4ec2-83a7-8354c711a636.png)
- Set environment values
  - Set `DATABASE_URL` to your planetscale db or other online db instance
  - Set `PORT` to `10000`
    - I think this is mandatory, the app seemed to not work without
  ![image](https://user-images.githubusercontent.com/14286113/197524126-173bc794-1a4d-41a5-9907-6d789cece2eb.png)
- If app is not deployed automatically, then do manual deploy 
  - ![image](https://user-images.githubusercontent.com/14286113/197524343-69371c44-789e-4524-bbcd-2a70ba54c694.png)
- Deployment can take a while
  - Check your events to see if it was success or not
  ![image](https://user-images.githubusercontent.com/14286113/197524535-88423206-d02a-452b-bbc0-11de43687a0a.png)
