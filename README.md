# Health Guard

A Flutter app for tracking health data, with separate screens for patients,
doctors, family members and admins. It is a frontend prototype: there is no
backend in this repo and nothing is saved between runs. Logins are faked, and the
patients, doctors, vital readings and reports you see are sample data generated
in the app.

## What it does

- Patients get a dashboard with a bar chart of a monthly health score and a line
  chart for each vital over the last 30 days: heart rate, systolic and diastolic
  blood pressure, blood oxygen and temperature.
- Patients can add, edit and delete vital log entries, set up medication reminders
  (name, dosage, time, days of the week, on/off), search for a doctor by name and
  send a link request, and link family members by ID.
- Doctors see a searchable list of their patients. Opening a patient shows their
  vital charts and a list of medical reports that the doctor can add, edit or delete.
- Family members link to a patient by ID and can view that patient's charts.
- Admins see doctors split into verified and unverified lists and can verify or
  unverify each one.
- Every role has a profile screen for editing their details, and there is a
  registration form with validation.

Medication reminders are stored in a list only. They don't schedule any
notifications.

## How it's built

Flutter and Dart, using plain StatefulWidgets and setState. The logged-in user is
held in memory by a singleton `AuthService`. Charts are drawn with `fl_chart`.
The app also uses `intl` for date formatting, `uuid` for report IDs, and
`flutter_svg` for the splash screen icon.

Code is split into `lib/screens` (one folder per role), `lib/models` and
`lib/widgets` (the drawer and the two chart widgets).

## Running it

    flutter pub get
    flutter run

To log in, enter `patient`, `doctor`, `family` or `admin` as the username and `x`
as the password. The username picks the role. Registration only shows a
confirmation message. It doesn't create an account.
