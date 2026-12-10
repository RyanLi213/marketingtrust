# To-do

Active tasks only. Finished tasks move to `DONE.md` with the date.

### Base Idea
I initially came put with a marketing startup for blue-collar and trades businesses in North America (Canada and the US). I would build websites and run online marketing for owners who don't know how to do it themselves.

### Later: tech stack for client websites
- If I build websites for customers, start with this stack: Next.js (TypeScript) hosted on Vercel, Docker, Google Cloud or AWS for the backend, Neon for the Postgres database, and Clerk for sign-up and sign-in.
- Neon is only for the first setup. Once a client grows, we may need to swap to a bigger managed database, like Google's Cloud SQL or Amazon RDS. Both run Postgres too, so the data moves over without a rewrite.
- If a customer needs to scale in other ways, look at other options then.
- Set up a CI/CD pipeline with GitHub Actions. CI runs every check the project needs on each pull request, for example lint, type checks, tests, end-to-end tests, coverage minimums and the production build, and it grows as the project does. CD deploys automatically once CI passes on `main`: the backend's Docker image goes to the cloud, and the website goes out through Vercel.
- Once CI exists, add its check under "Require status checks to pass" in the `main` ruleset.