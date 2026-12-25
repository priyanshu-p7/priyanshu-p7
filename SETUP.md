# Install your Cyber Blue GitHub profile

1. Open https://github.com/priyanshu-p7/priyanshu-p7. If it doesn't exist yet, create a public repository named exactly `priyanshu-p7` in your own GitHub account.
2. Replace its root `README.md` with the supplied file.
3. Add the supplied `.github/workflows/snake.yml` at that exact path (the dot-prefixed folder may be hidden in your file explorer).
4. In the repository's Settings → Actions → General, ensure Actions are enabled and the workflow is permitted to write repository contents. The workflow requests `contents: write` at job level.
5. Open Actions → Generate contribution snake → Run workflow. Once the run succeeds, it will publish two SVGs to the `output` branch. The collapsible snake in the profile will then work.
6. Pin the three relevant repositories on your GitHub profile (including the collaborative BBD College Papers repository if GitHub allows you to pin it).
7. Check all project links and update the static CGPA, solved-problem count, rating and achievements whenever they change.

No custom personal access token or GitHub Pages site is needed. The SVG files are generated daily using GitHub contribution data.

The README's blue dark cards and banners work across themes; the overall page background is determined by the viewer's GitHub appearance settings. External statistics and badge providers can sometimes be unavailable or rate-limited. The workflow has not been executed in your GitHub account.

Workflow reference: https://github.com/Platane/snk
