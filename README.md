# SpeakBack v1.1
Zero-cost, local-only speaking practice PWA. No build step or backend.

## Deploy
Upload all files in this folder to the root of a GitHub Pages repository (or the speakback subfolder of your existing site). Enable Pages from the appropriate branch and folder. Open the HTTPS URL. On iPhone Safari, Share > Add to Home Screen. Install before recording because storage may differ between Safari and standalone mode.

## Use
Choose a scenario, record, listen, rate all three criteria, repeat, and compare. History resumes saved sessions. Export audio via the share sheet or download fallback. Settings shows audio size and deletes all data. No recording is uploaded by the app. Export important files; browser storage is not a backup. Keep the app foregrounded and screen unlocked. Recording stops when the page becomes hidden if the browser delivers that event.

## Implementation notes
Sessions and audio blobs are stored together in one IndexedDB object store for atomic saves. Recording formats are detected at runtime. The live meter is an audio level meter, not speech analysis. A 90-second foreground timer limits recording. Countdown precedes microphone permission on first use. Scores are manual. Audio-only deletion preserves ratings. Service worker caches static assets only. To release an update, change the header version, cache name and documentation together. No Firebase rules required.

## Release checks
Syntax and package checks performed; actual Safari, installed iOS PWA, Android, microphone, file share, storage eviction and upgrade tests pending. Test recording twice, playback, rating, reopening, offline launch, export to Files, deletion and update on real hardware before relying on the app.

Suggested commit: feat: launch SpeakBack v1.1 local speaking practice PWA

## v1.1 educational upgrade
Welcome guide with persistent opt-out and Settings reset; Learn tab with 30 offline lessons, completion tracking, detailed expandable rubrics, guided listening and rule-based lesson recommendations. Preferences and lesson completion use localStorage; existing IndexedDB schema is unchanged. Recommendations use lowest self-score (ties follow clarity, structure, delivery order); no audio analysis. Delete all practice data removes sessions only, not learning preferences. Test welcome opt-out/reset, lesson completion, recommendations and return to assessment, upgrade with existing recordings, and offline lessons on actual iPhone. Upload all files together, then use Check for updates. Suggested commit: feat: add SpeakBack v1.1 learning and guided assessment.

## v1.2
Adds platform-specific installation instructions and local JSON backup/restore (audio encoded as base64). Merge preserves existing session IDs and unions lesson progress; replace overwrites sessions and preferences. Session writes are atomic; preferences are stored separately. Export files are unencrypted. Backup export time indicates handoff/download initiation, not verified file persistence. Large files require memory; test on target devices. Reminders are in-app only. No database schema change. Upload all files including backup.js and update the installed PWA.

## v1.3 learning update
All 30 lessons have expanded discussions, application steps and reflection prompts. Existing completion flags are retained. The final assessment unlocks only when all 30 distinct lessons are marked completed. It contains 30 questions (one per lesson), shuffled questions and choices, a 24/30 passing target, unlimited retakes and explanations after submission. Unfinished quiz attempts are not saved. Completed attempt summaries are stored locally and included in backups; v1.2 backups remain importable. Merge deduplicates attempt IDs; replace restores the backup's attempt history. No AI or backend. Test the lock, completion, unmarking, scoring, backup/restore and offline access on target devices before release.

## v1.4 Confidence & Guided Practice
Default Just Speak mode has no ratings. Guided Practice uses nine optional observations and rounded 1–5 suggestions; unknown or incomplete criteria remain unrated. Independent Practice retains original rubrics. Existing sessions default to independent mode. Learn includes 15 written examples with optional local device speech synthesis and 15 training exercises (delivery exercises are text situations). Seven-day challenge completion is manual. Confidence is optional and self-reported. Backup includes new session fields, challenge progress and mode preference; old backups remain supported. No new backend or paid services. Test on physical iOS and Android before public launch.

## v1.5 Final refinement
Removed synthetic sample playback and speech synthesis; written examples and user audio remain. Added muted teal and blue surfaces, navy header, selected-control highlights, keyboard focus styling and navigation accessibility labels. No storage schema or backup format change. Physical device and browser regression tests remain required.
