# ChatGPT Skills for TESOL

A presentation website for two professional development sessions by Michael Decker (michael.decker@kfupm.edu.sa).

[Presentation website](https://gptskills-pd.kfupm-pep.workers.dev) · [Skills folder on Google Drive](https://drive.google.com/drive/folders/1fDFypqAcdm9DuO4LlUsqSDJMh5raNaD8?usp=sharing)

## Skill downloads

The header menu links to the [EFL Item Writer ZIP](public/downloads/efl-item-writer.zip) and the [Build a TESOL Self-Study Site ZIP](public/downloads/build-a-tesol-self-study-site.zip). The same ZIPs are available from the [Google Drive folder](https://drive.google.com/drive/folders/1fDFypqAcdm9DuO4LlUsqSDJMh5raNaD8?usp=sharing).

After each edit to either skill, export a fresh ZIP for the updated skill. Upload it as a new version of the existing file in the Google Drive folder first, then replace the matching ZIP under `public/downloads/` and commit it to `main`. Once Cloudflare deploys, verify that the Google Drive and live website downloads match the new ZIP.

## Editing and previewing

Edit the sections in `public/index.html`. Add future demo assets under `public/` and link to them with relative paths. To preview the site, run `python3 -m http.server 8000 --directory public` and open <http://localhost:8000/>.

Use the left and right arrow keys or the Previous and Next buttons to move between sections. Each section has a shareable URL.

## Cloudflare Workers

Use `main` as the production branch and the repository root as the build root. The site needs no build command. Deploy with `npx wrangler deploy`. The Wrangler configuration publishes `public/`.

## License

Original presentation material by Michael Decker is licensed under [CC BY-SA 4.0](LICENSE). The KFUPM logo is used for identification.
