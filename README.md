# LuxeTouch CI test repository

This starter checks that GitHub Actions can boot an iPhone simulator and an Android emulator and run a Maestro assertion on each. The flows open each device's built-in Settings app. There are no LuxeTouch builds, production credentials, or publishing steps.

## Run the pilot

1. Create a private GitHub repository named `luxetouch-ci-test`.
2. Commit the extracted contents to `main`, including the two directories beginning with a dot. Push `main` to GitHub.
3. Create and push a `dev` branch. Open **Actions → Mobile smoke tests** and check the **iOS smoke** and **Android smoke** jobs.
4. To test the failure path, change one of the assertions on `dev` to text that cannot appear, push, and confirm the corresponding job fails. Restore the assertion afterward.

The workflow also runs when you open or update a PR into `main`. If your GitHub plan supports required checks for the repository, set both smoke jobs as required after their first successful PR run.

Once the runner pilot passes, replace the Settings flows with the Customer and Therapist app identifiers and install their simulator and emulator builds before running Maestro. Add the Laravel job when the pilot has access to the backend source and its test dependencies.
