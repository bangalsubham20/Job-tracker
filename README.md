# Rolelog

Rolelog is a job application and interview preparation tracker for 2026 B.Tech CSE graduates applying off campus. Compare openings, keep track of the resume you sent, and plan what to practice before your next interview.

Built with HTML, CSS and vanilla JavaScript. No build step, backend or API key is required.

## Run locally

```bash
git clone https://github.com/bangalsubham20/Job-tracker.git
cd Job-tracker
python -m http.server 8000 --bind 127.0.0.1
```

Open [Rolelog](http://127.0.0.1:8000) in your browser. On Windows, use `py` if the `python` command is unavailable. Press Ctrl+C in the terminal to stop the server.

## Track your first application

1. Select **Add job** and enter the company, role, eligibility, location, required skills and official application URL.
2. Choose a track and assign a match rating. Use **DevOps intern · PPO** only when the employer confirms a pre-placement offer opportunity. Keep unconfirmed internships in **DevOps / Cloud**.
3. Use **Filters** to sort by best match or deadline. Select two or more jobs and click **Compare** to review them side by side.
4. After applying, open the job, change its status to **Applied**, record the resume and cover-letter versions, and set a follow-up date.

Saved openings appear as expired after their deadline. Applications already submitted retain their status.

## Workspace

| View | What you can do |
| --- | --- |
| Job tracker | Search and compare Java / Spring Boot, DevOps intern · PPO, DevOps / Cloud and Software / Web roles |
| Target roles | Define the roles and skills you want to focus on |
| Documents | Save version names, links and notes for resumes and cover letters |
| Follow-ups | Review reminders by date and mark them done |
| Interview prep | Write answers to technical, project and behavioral questions |
| Coding practice | Open practice problems and track completed solutions |
| Skill gaps | Rate your confidence and record topics to revisit |
| Weekly goals | Set and complete goals for each Monday–Sunday week |

## Data and privacy

The public version starts with an empty job list. Jobs are entered manually, and reminders appear inside the app.

Rolelog saves changes in browser `localStorage`. Use the same browser profile, host and port to return to your records. Changing devices, switching between `localhost` and `127.0.0.1`, or clearing browser data can leave you looking at an empty tracker.

Use **Backup → Export JSON** before switching devices or clearing site data. **Import backup replaces the current records.** Keep exported files private because they may contain application details and document links.

## Project structure

- `index.html` contains the page layout and styles.
- `app.js` handles views, filters, comparison, forms, practice lists and local storage.

## Author

**Subham Bangal** · [Portfolio](https://www.subhambangal.me/) · [LinkedIn](https://www.linkedin.com/in/bangalsubham20) · [GitHub](https://github.com/bangalsubham20)
