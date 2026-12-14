# Aftertaste

Aftertaste is a minimalist digital journal for books, films, anime, manga, and manhwa. Capture ratings, thoughts, completion dates, covers, and personal collections in a quiet, journal-inspired interface.

## Features

- No account or login required
- Record and rate books, films, manga, manhwa, and anime
- Write thoughts and additional notes
- Track finished and in-progress entries
- Organize entries into custom shelves
- Edit a local profile and add cover/avatar images
- Revisit finished stories after a little time and keep dated reflections
- Search entries and view reading/watch statistics
- Export and restore a JSON backup
- Responsive, mobile-inspired interface

## Preview

><img width="498" height="877" alt="Aftertaste mobile interface preview" src="https://github.com/user-attachments/assets/185e4964-bfee-458f-a72e-a500f0347758" />

## Built With

- HTML5
- CSS3
- Vanilla JavaScript
- IndexedDB

## Run

Open `index.html` using VS Code Live Server, or deploy the project to a static host such as GitHub Pages. No database or credentials need to be configured.

## Data and backups

Entries, shelves, profile details, and uploaded images are saved in IndexedDB in the current browser. No journal data is uploaded or synced. People using their own browser profiles get separate journals, but people sharing the same browser profile will see the same local journal.

Download a backup from **Profile → Download Backup** before clearing browser data or switching devices. Use **Restore Backup** to import it; restoring replaces the journal currently saved in that browser.

Finished entries return to **A little later** on the home screen seven days after their completion date. After a reflection, they can resurface again thirty days later. This is an in-app prompt, not a notification; it appears when the journal is opened.

The previous Supabase-backed version's data is not automatically imported. Keep the old Supabase project/deployment until any existing cloud entries have been separately exported or copied.

## Project Structure

```
aftertaste/
├── index.html
└── README.md
```

## Author

Developed by **Adilah** as a personal web application project.
