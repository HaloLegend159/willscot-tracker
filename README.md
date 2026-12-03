# WillScot job tracker: setup

This site runs on GitHub Pages (free hosting for the page) and Firebase (logins and the database). Setup takes about 20 minutes.

**Never upload `willscot-data.json` or any backup file to GitHub.** A free GitHub Pages repo is public, so anyone could read them. The repo only holds the page code. Your job data lives in Firebase, behind the logins.

---

## 1. Create the Firebase project

1. Go to https://console.firebase.google.com and click **Create a project**. Name it something like `willscot-tracker`. You can turn off Google Analytics.
2. On the project home page, click the **web icon `</>`** to add a web app. Name it, but **don't** check Firebase Hosting.
3. Firebase shows a `firebaseConfig` block. Copy those values into **`config.js`**, replacing the `PASTE_...` placeholders.

## 2. Turn on logins

1. Go to **Build > Authentication > Get started**.
2. On the **Sign-in method** tab, enable **Google** (pick your email as the support email) and **Email/Password**.
3. On **Settings > Password policy**, require at least 8 characters.
4. On **Settings > Authorized domains**, click **Add domain** and add `halolegend159.github.io`. If you put the site on its own domain later, add that domain too.

## 3. Create the database and lock it down

1. Go to **Build > Firestore Database > Create database**.
2. Pick **Start in production mode**. For the location, `nam5 (United States)` is fine. You can't change the location later.
3. Open the **Rules** tab, delete what's there, paste in all of **`firestore.rules`**, and click **Publish**.

## 4. Put the site on GitHub Pages

1. On GitHub, create a new repository, for example `willscot-tracker`.
2. Upload `index.html`, `config.js`, `firestore.rules`, `README.md` and `.gitignore`. **Not** `willscot-data.json`.
3. Go to **Settings > Pages**. Under Source, choose **Deploy from a branch**, then branch `main`, folder `/ (root)`, and save.
4. After a minute the site is at `https://halolegend159.github.io/willscot-tracker/`.

## 5. Make yourself the admin (one time)

1. Open the site and sign in. It will say your account is waiting for approval. That's expected.
2. In the Firebase console, go to **Firestore Database > Data > users**. Click your document (it shows your email), then click the `role` field and change `pending` to `admin`.
3. Go back to the site. It opens by itself, and you'll see a **Users** button.

## 6. Load the current jobs

1. On the site, tap **Users**, then **Load data file**, and pick `willscot-data.json`. This loads 23 jobs, 11 leads, 15 follow-up tasks (all in the Unassigned queue) and the schedule notes.
2. Afterward, keep that file somewhere private, or delete it.

## 7. Add your team and choose what each person sees

Send people the site link. They sign in with Google or create an email account, then wait at "Almost there." Open **Users** and set each person's role:

| Role    | Can do |
|---------|--------|
| Viewer  | Look at whatever their access allows. Can finish tasks assigned to them, and fill in a job detail they're asked for |
| Editor  | Everything a Viewer can, plus add and change what their access allows, and assign tasks (needs "Everyone's tasks") |
| Admin   | Everything: all jobs, all money, users, access, workflows, data loading and backups |
| Removed | Nothing. The account is blocked and can't sign up again |

**Viewers and Editors start out seeing nothing.** Under each person, open **Access** and tick:

- **Sections:** Jobs list, Dollar amounts and totals, Costs and gross profit, Everyone's tasks, Schedule and notes, PDF export.
- **Which jobs:** by purchasing group (A-74 Omaha / Fremont, A-60 Minneapolis, B-21 Des Moines), jobs with no group, and Leads.

Changes take effect on their screen right away. This is enforced by the database rules, not just hidden on the page: the dollar amounts and the costs are stored in separate records (`amounts` and `costs`), and Firebase refuses to send them to anyone without that access. A person always sees tasks assigned to them, even without "Everyone's tasks."

Two things to know:
- The job **notes** field is plain text. If a note mentions a dollar figure, anyone who can see that job can read it.
- PDF export only exports what the person can already see.

You can't change your own role from the page, so you can't lock yourself out by accident. Every job shows who saved it last and when.

## 8. Tasks

The **Tasks** tab lets Editors and Admins assign a task to anyone who's been approved. A task can have a due date, details and a linked job.

- **Assigned to me** is everyone's to-do list. The red number on the tab is how many open tasks you have.
- **Viewers** can't create tasks, but they can mark their own tasks done.
- **Job cards** list that job's tasks and have an **Add task for this job** button.
- **Overdue** tasks are shown in red.

**Workflows (chained tasks).** Under **Users > Workflows > New workflow**, build a list of steps. For each step you set what to do (a message, or "ask for a job detail" such as the invoice sent date), its priority, an optional due date counted in days from when it starts, and the people who handle it. If you pick several people, they take turns.

You can start a workflow on a job in two ways: open the job and tap **Start workflow**, or tick **Start automatically on every new job** (optionally only for certain groups). When someone finishes a step, the next step is created for the same job and sent to that step's people, with an email if alerts are on. This continues until the last step is done or the job is marked closed. Viewers can hand a step on too, and the rules only let them create the exact next step the workflow defines.

Each task also has a **priority** (Low, Normal, High or Urgent). Urgent and High tasks sort to the top and get a colored tag.

There are two kinds of task:
- **Message:** a normal task. You write what needs doing, they do it and tick it off.
- **Ask for a job detail:** you pick a job and the one detail you need, such as "Inspection completed date" or "Materials cost". The person gets a box for just that value. When they tap **Save to job**, the value goes straight onto the job card and the task closes with their answer. They can fill in only that one detail, even if they're a Viewer, and the database rules check this too.

**Unassigned and auto-assign.** A task can be left **Unassigned**. It then waits in the **Unassigned** tab until someone picks it up. Under **Users > Auto-assign tasks**, an admin can:
- tick the people who should share incoming work, turn auto-assign on, and save;
- then choose **Auto-assign (next in rotation)** as the assignee on any task, which hands it to the next person round-robin;
- or tap **Assign all unassigned tasks now** to deal out the whole queue, highest priority first.

Each person gets the normal email alert. The rotation is stored in Firestore under `settings/autoAssign`, so smarter rules (by branch or by contact, for example) can be added later without changing your data.

Tasks work without email. Section 9 turns on the email alerts.

## 9. Email alerts for new tasks

When someone is assigned a task, the page adds an email to a `mail` collection in Firestore. Firebase's official **Trigger Email from Firestore** extension sends it. Until you install the extension, those emails just wait in the queue and nothing breaks.

**a. Upgrade to the Blaze plan.** Extensions require it. Blaze is pay-as-you-go, but a small team stays inside the free allowance, so it should cost $0. In the Google Cloud console, go to **Billing > Budgets & alerts** and set a budget alert of something like $5 so you'd hear about any charge.

**b. Get a sending password.** The simplest option is a Gmail or Google Workspace account:
1. Turn on 2-step verification for that Google account.
2. Go to https://myaccount.google.com/apppasswords, create an app password named "Job tracker", and copy the 16-character code.

A business mail service like SendGrid, Brevo or Mailgun works too. Use the SMTP details it gives you.

**c. Install the extension.** In Firebase, go to **Build > Extensions**, search for **Trigger Email from Firestore**, and click **Install**. Fill in:

| Setting | What to enter |
|---|---|
| Authentication type | Username & password |
| SMTP connection URI | `smtps://YOUR_EMAIL%40gmail.com@smtp.gmail.com:465` (write the @ in your address as `%40`) |
| SMTP password | The 16-character app password |
| Email documents collection | `mail` |
| Default FROM address | `Job Tracker <YOUR_EMAIL@gmail.com>` |
| Users collection | `users` |

Leave the rest at their defaults. If your version of the installer has no separate password box, put the password in the URI instead: `smtps://YOUR_EMAIL%40gmail.com:APPPASSWORD@smtp.gmail.com:465`.

**d. Test it.** Assign a task to someone else. They should get an email titled "New task: ..." with an **Open task** button. If nothing arrives, open the email's document in **Firestore > mail**. The extension writes a `delivery` field there that shows the error.

How it's protected:
- Only Editors and Admins can queue an email.
- Each email goes to exactly one approved person.
- Nobody can read the queue from the page.
- The email address is looked up on the server from the `users` collection, so the page never sees anyone's email.
- Emails go out when a task is created or reassigned to someone. You don't get emailed about tasks you assign to yourself.

---

## Security checklist

- **Encryption.** Firebase encrypts the database at rest and uses TLS (HTTPS) for all traffic. GitHub Pages serves over HTTPS. In GitHub, go to **Settings > Pages** and check **Enforce HTTPS**.
- **Access.** The rules in `firestore.rules` are what actually enforce roles, on Google's servers. Even someone who edits the page code can't read or change data without the right role.
- **Your accounts.** Turn on 2-step verification for the Google account that owns the Firebase project, and for GitHub.
- **Backups.** Admins can tap **Users > Download backup** to save a JSON copy of everything. Do this regularly and store it somewhere private, not GitHub.
- **Budget alert (optional).** The free Spark plan can't bill you. If you ever upgrade to the Blaze plan, set a budget alert first.
- **What not to store.** Keep Social Security numbers, bank account numbers and card numbers out of the notes fields.
