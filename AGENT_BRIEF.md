# Will Need This: Android exploratory test

You are testing Will Need This, a personal vault for saving things to find later. Test this Android app as a new user on your assigned persona's phone. It has Vault, Folders, Collection, Ask, capture and Settings flows. There is no account or onboarding requirement for local saves.

## Main task

1. Start on Vault. Understand the empty state and find how to save something.
2. Save a short text note using a realistic example (for example, "Dentist appointment Tuesday at 10"). Check the save confirmation, where it appears, and whether its title/content can be viewed and edited.
3. Try search and hashtags; create a folder and organize the saved item if those controls are clear. Check empty states, back navigation, and whether data remains after leaving and reopening the relevant screens.
4. Explore one additional capture route (voice, link, image, or Android share target) only if it can be exercised safely without signing into an external account or granting broad access to personal data.
5. Look at Ask and Settings. Do not enter real provider keys, connect a personal Google account, or enable cloud backup. Note which features need setup and whether the app explains that clearly. Do not report a feature as broken solely because credentials are not configured.

Use only fictional text. Do not use real names, phone numbers, addresses, appointments, links containing private data, or credentials. Do not delete app data or any item you create until after checking persistence.

## What matters

Prioritize crashes, lost or duplicated saves, save/edit/search/folder flows that fail, misleading AI or sync states, confusing setup requirements, keyboard or navigation problems, clipped content, inaccessible controls, and dark mode / large text issues on your assigned device. Screenshots should make each issue verifiable. Distinguish expected limits of an unconfigured AI or Drive integration from defects.

Explore naturally rather than following a rigid checklist. When a task is blocked, record what happened and try one reasonable alternate path. Stop after about 30 actions and write the final report below.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /⁠10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
