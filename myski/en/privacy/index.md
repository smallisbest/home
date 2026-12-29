# DeepWinter Ski Privacy Policy

[한국어](../../privacy/) · [Support](../) · [User guide](../manual/)

This policy covers the iPhone app operated by Seungyeon Hong. The existing policy for MySki 1.0 and 1.1 took effect on December 26, 2026. The online provisions apply to DeepWinter Ski 1.2 from its release date.

## Local use

MySki 1.0 and 1.1 do not send location or runs to the developer. In 1.2, Online & Sharing is off by default. While off, your profile and run summaries stay on your device. Location powers the position marker, run detection, distance and speed estimates. Recording can continue with the screen locked. Browsing resorts does not require location access.

## When you enable online features in 1.2

- Favorite friends’ IDs sync with your account. Camera images and biometric data stay on your device. For transfers, the server processes hashes of QR and recovery codes, a pending device credential hash and a confirmation number. QR codes expire after five minutes. Replacing a recovery code invalidates the old one. A completed transfer removes all issued codes and retains a one-way hash to block the old credential.
- We process a generated user ID, authentication information and recent connection activity to create and maintain your account. No real name or phone number is required.
- We store your searchable nickname, tags, discovery preferences, follows, blocks and sharing permissions. Optional details include a photo, name, gender, country and city. Occupation, workplace and religion require separate opt-in. Private entries also sync. Each field’s visibility controls who else can see it.
- We sync existing and new runs, including run ID, trail, time, distance, duration and peak speed. Pending updates may transfer on reconnection.
- If location updates are enabled, we use the latest coordinates, accuracy, timestamp, activity, resort, trail and run count for location sharing and discovery. Updates during recording default to on. Separately enabling updates outside recordings can send locations in the background and away from resorts.

## Who can see your location

Choose no sharing, resort only or also outside resorts for each person. Separately, enabling sharing for a tag lets users with that tag see your position inside resorts. Detailed updates require approval and last five minutes. A position disappears from other users’ views after three minutes. This display limit is separate from deletion.

## Retention and control

The latest position may remain until replaced or cleared. Account, profile, relationship and run data remain until deleted from the service. Edit your profile or turn off updates and online mode in Settings. Revoke access under iPhone Settings → Privacy & Security → Location Services. Turning off online mode or deleting the app leaves existing server data in place. Deleting the app removes local app data. Backups depend on your Apple settings.

We use [Apple Maps](https://www.apple.com/legal/privacy/data/en/apple-maps/) for the base map. We do not serve ads or track you across apps or websites.

For access, correction, deletion or consent withdrawal, email [Seungyeon Hong](mailto:offsidus@gmail.com). We use your email address and message to respond. Please leave out credentials and precise locations. Changes and effective dates will appear here.

## Delete Account

Stop recording and choose Settings → Delete Account. Once registration succeeds, this option is available even with online mode off. You can cancel in the confirmation dialog. Completing deletion requires an internet connection.

Confirmation removes the account, profile, photo, latest position, connections and runs from the service and clears credentials, profile and runs on this iPhone. This includes unsynced runs and cannot be undone. If confirmation fails, sync pauses. Check your connection and tap Delete Account again. Enabling online mode after deletion creates a new account.

We retain a one-way revocation value to prevent delayed requests from recreating the account. It is not used for login.

We store registration order, join time, the first-week change count and the latest subsequent change time until account deletion. To prevent nickname reuse for 30 days after deletion, we keep a separate nickname hash and expiration time. After expiry the name is available and the expired value is removed on the next server startup or successful nickname registration or change.
