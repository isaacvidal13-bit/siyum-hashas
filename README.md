# Siyum Dashboards

This repository contains two independent dashboards:

- **Siyum HaShas:** `/shas/index.html`
- **Siyum HaZohar:** `/zohar/index.html`

Deploy each as a separate Netlify site from this same GitHub repository, using an independent publish directory:

- HaShas site: `shas`
- HaZohar site: `zohar`

Both dashboards use the same Supabase project and authentication, but their progress data remains separate:
- HaShas: `siyum_progress`
- HaZohar: `zohar_progress`

Do not rename either table or the dashboard-specific local storage keys without a deliberate data migration.
