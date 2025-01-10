The front end and back end of the progressive web app have been deployed and hosted. This page gives instructions on deployment.

## Frontend
The front end is currently deployed and hosted on Netlify. While it is possible to set up CI/CD and it has been set up for this repository, there were some issues and it's much easier to do it manually for now.

To do this, you'll need to install Netlify CLI.

Once you have made all changes that have been committed and pushed, switch to staging. Run the following commands:
```zsh
git switch staging
git pull --rebase origin testing
```

Then in the react-frontend directory of the project:
```zsh
npm install -g netlify-cli
cd react-frontend
netlify login
netlify build
netlify deploy
```

## Backend
The backend has been deployed to Render. 

The following screenshot shows the current settings to ensure CI/CD is working:
<img width="1680" alt="Screenshot 2025-01-10 at 9 04 24 AM" src="https://github.com/user-attachments/assets/b95a8784-2fea-4675-ac1e-0e7e669c2c76" />
