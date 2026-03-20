# Germany's Expansion During World War II

This folder is ready to publish as a static GitHub Pages site.

## Files

- `index.html` - main student website
- `styles.css` - site styling
- `script.js` - interactive timeline and quiz
- `worksheet.html` - separate worksheet
- `pdf_images/` - images extracted from the PDF and used by the timeline

## Publish with GitHub Pages

This repo now includes a GitHub Actions workflow for Pages deployment. That is
the most reliable option for a fresh restart.

1. Create a new GitHub repository.
2. Upload all files in this folder to the repository root.
3. In GitHub, open `Settings` -> `Pages`.
4. Under `Build and deployment`, choose:
   - `Source`: `GitHub Actions`
5. Push to `main` or run the workflow manually from the `Actions` tab.
6. Wait for GitHub Pages to publish the site.

Your public site link will look like:

`https://your-username.github.io/your-repository-name/`

## Notes

- `.nojekyll` is included so GitHub Pages serves the site as plain static files.
- All links and asset paths are relative, so the site works correctly on GitHub Pages.
- The workflow file is at `.github/workflows/pages.yml`.
