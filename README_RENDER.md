# Deploy this site to Render (Static Site)

This project is a static website (plain HTML/CSS/JS). You can host it for free on Render as a Static Site.

## 1) Prepare the repository

1. Create a new GitHub repo (or use an existing one).
2. Add all files from this folder and push to GitHub.

```bash
# From C:\Users\proce\Desktop\Receptionist
git init
git add .
git commit -m "Initial commit"
# Create a new GitHub repo and copy its URL, then:
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## 2) Create a Static Site on Render

1. Go to `https://dashboard.render.com` and log in.
2. Click New → Static Site.
3. Connect your GitHub account and select your repository.
4. Settings:
   - Name: `country-club-gym-employee-portal` (or anything you like)
   - Build Command: leave empty (no build)
   - Publish Directory: `.` (project root)
5. Click Create Static Site.

Render will deploy automatically. Subsequent pushes to `main` will auto-deploy.

## 3) Custom domain (optional)

- In the site’s Settings on Render, add your custom domain and follow DNS instructions.

## Notes
- `render.yaml` is included; it’s optional for static sites but documents the setup.
- Make sure your entry file is `index.html` located at the project root.
