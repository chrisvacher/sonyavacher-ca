## Vercel build costs

Every push to GitHub starts a Vercel build, and Vercel bills each build by the CPU minute (Standard machines included, with or without concurrent builds). Keep builds to the ones that matter.

1. Commit as often as you like, but push only when a batch of work is finished or when Chris asks. One push at the end of a session costs one build; ten pushes cost ten.
2. Run the production build locally (npm run build) and fix any errors before pushing. A failed Vercel build is paid for, and so is the build that fixes it.
3. Push straight to main. Don't push work-in-progress branches, because every branch push also builds a preview.
4. Don't deploy with the Vercel CLI (vercel / vercel --prod) when the git push already deploys. That builds the same code twice.
5. Never change the build machine type, turn on On-Demand Concurrent Builds, or add build steps that run on Vercel without asking Chris first.
6. Keep the `ignoreCommand` in vercel.json. It skips the build when everything pushed since the last deployment is markdown at the repo root or under docs/. Markdown anywhere else (prompts, content, articles) still builds.
