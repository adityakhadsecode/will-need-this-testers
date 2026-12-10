# Will Need This test setup

This repository tests the public Android app in `adityakhadsecode/will-need-this` using the native Gradle build and `com.willneedthis.app`. The workflow checks out the app's `main` branch, including its `whisper.cpp` submodule, builds a debug APK, and runs the default English Android personas. iOS is disabled because this app is Android-only.

## Run a test

After setup, dispatch **Agent testers** from the Actions tab, or run:

```powershell
gh workflow run agent-testers.yml -R adityakhadsecode/will-need-this-testers
```

The saved workflow defaults test two Android personas (`anna,malik`). To test one persona, pass `-f android_personas=anna`. To test another committed app branch, pass `-f ref=branch-name`.

Results are encrypted in the Actions artifacts. Keep the private decrypt key on the machine used for setup; download and decrypt a run with:

```bash
bash scripts/collect.sh RUN_ID
```

The app repo currently has uncommitted local changes in the development workspace. GitHub Actions builds the committed app branch only, so those edits must be committed and pushed before a run can include them. Do not commit the private results key.