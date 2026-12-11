# campus-emulator-ci

GitHub Actions automated emulator test for the campus-service app
(own application testing only; ephemeral job, no keep-alive).

Workflow: `.github/workflows/campus-emulator-test.yml`
- Trigger: push to `campus-emulator-ci`, or workflow_dispatch
  (optional apk_url; empty = latest full APK from the update manifest).
- ubuntu-latest + KVM + budtmo/docker-android:emulator_14.0.
- Installs the APK, taps key paths (five tabs, search, sync dialog,
  services entry, theme switch), screenshots every step,
  framestats p50/p90/p99/jank, logcat; all uploaded as artifacts.

Source of truth in the workspace:
`~/workspace/campus-service-app/real-device-test/ci/`
(survey: `../CLOUD-PHONE-SURVEY.md`). Re-publish by pushing this
directory's contents to the `campus-emulator-ci` branch.
