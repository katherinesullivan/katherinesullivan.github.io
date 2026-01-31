# Personal Academic Website

A clean, professional personal website hosted on GitHub Pages.

## Setup for GitHub Pages

### Initial Setup

1. **Create a GitHub repository** (if you haven't already):
   - Go to [GitHub](https://github.com) and create a new repository
   - Name it `yourusername.github.io` (replace `yourusername` with your GitHub username) for automatic GitHub Pages hosting
   - Or use any repository name and configure GitHub Pages manually

2. **Push your files to GitHub**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Personal website"
   git branch -M main
   git remote add origin https://github.com/yourusername/yourusername.github.io.git
   git push -u origin main
   ```

### Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on **Settings** (in the repository navigation bar)
3. Scroll down to **Pages** in the left sidebar
4. Under **Source**, select:
   - **Branch**: `main` (or `master` if that's your default branch)
   - **Folder**: `/ (root)`
5. Click **Save**

### Access Your Website

- If your repository is named `yourusername.github.io`, your site will be available at:
  `https://yourusername.github.io`
- If you used a different repository name, your site will be available at:
  `https://yourusername.github.io/repository-name`

### Custom Domain (Optional)

If you want to use a custom domain:

1. Create a file named `CNAME` in the root directory with your domain name:
   ```
   yourdomain.com
   ```
2. Configure your domain's DNS settings to point to GitHub Pages (see [GitHub Pages documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site))

## Local Development

To preview the website locally:

1. Simply open `index.html` in your web browser
2. Or use a local server:
   ```bash
   # Using Python 3
   python3 -m http.server 8000
   
   # Using Python 2
   python -m SimpleHTTPServer 8000
   
   # Using Node.js (if you have http-server installed)
   npx http-server
   ```
3. Open `http://localhost:8000` in your browser

## File Structure

```
.
├── index.html          # Main HTML file
├── styles.css          # CSS styling
├── README.md          # This file
├── .gitignore         # Git ignore file
├── media/             # Images and media files
│   └── fotoperfil.jpg
└── info/              # CV and other documents
    ├── CV-En-KatherineSullivan.pdf
    └── CV-En-KatherineSullivan.docx
```

## Customization

- Edit `index.html` to update content
- Edit `styles.css` to change styling and colors
- Replace `media/fotoperfil.jpg` with your own profile photo
- Update contact links and social media URLs in the header and footer

## License

This website is personal and proprietary.
