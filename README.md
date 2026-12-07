# Decode Internship · Student Dashboard

A student-record dashboard with searchable cards, department filters, and Chart.js reports. Create or edit a record, then see the department averages and CGPA distribution update from the same dataset.

[Try the browser-local student dashboard](https://alanjoyes-student-dashboard.onrender.com/)

The hosted demo includes fictional records, browser-local create/edit/delete, reports, and CSV/JSON downloads. Add `?demo=1` to the local frontend URL to use the fixture without starting a backend.

## Run locally

Requires Node.js and npm. The included JSON backend works without a database.

```sh
cd backend
npm ci
npm run start-json
```

From the repository root in another terminal:

```sh
python3 -m http.server 8000 --directory frontend
```

Open http://localhost:8000. The frontend uses `http://localhost:5000` when served locally. The JSON backend uses `backend/students.json` by default. Set `STUDENTS_FILE` to a copy if you want to preserve the original sample.

For MongoDB, copy `backend/.env.example` to `backend/.env`, configure `MONGODB_URI`, and run `npm start` from `backend/`. The same frontend supports both numeric JSON IDs and MongoDB IDs. See [MongoDB migration notes](MONGODB_MIGRATION.md).

| Endpoint | Action |
| --- | --- |
| `GET /students` | List students |
| `POST /students` | Add a student with `name`, `department`, and `cgpa` |
| `PUT /students/:id` | Update a student |
| `DELETE /students/:id` | Delete a student |

The API has no authentication. Run locally or use fictional records for demos.

The hosted demo links to optional accounts. See the [portfolio account setup](https://github.com/alanjoyes7/alanjoyes7#optional-portfolio-accounts) to activate email/password authentication with Firebase Spark. The public demo remains available and does not share or sync its sample data with the account page.
