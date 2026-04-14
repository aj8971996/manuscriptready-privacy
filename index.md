---
title: ManuscriptReady Privacy Policy
---

# ManuscriptReady — Privacy Policy

**Last updated:** April 14, 2026

ManuscriptReady is an Android application that helps writers prepare short-story and novel manuscripts for submission. This policy explains what data the app handles and what it does not.

## What stays on your device

- Manuscript files you import (`.docx`, `.txt`) and the parsed content derived from them.
- Metadata you enter (title, byline, legal name, contact information).
- Application preferences (selected category, theme).

All of the above is stored locally on your device using Android's SQLite storage. It is not uploaded to any server operated by ManuscriptReady or any third party.

## What the app does not do

- It does not create an account or require a login.
- It does not upload manuscripts, metadata, or any derived content to any remote server.
- It does not include analytics, advertising, or tracking SDKs.
- It does not share your data with third parties.
- It does not request network permissions for its own data-handling operations.

## Permissions the app requests

- **Access to documents you explicitly select** via the system file picker, for the sole purpose of importing your manuscript. The app never browses or accesses files you have not explicitly selected.

## Exporting files

When you export a formatted manuscript, the app generates a file on your device and hands it to Android's share sheet. Where that file goes from there is controlled by you and by the destination app you share to (email client, cloud drive, messaging app, etc.). ManuscriptReady has no visibility into or control over the destination.

## How manuscripts are parsed

ManuscriptReady parses `.docx` files on your device using the open-source [`fflate`](https://www.npmjs.com/package/fflate) library for archive reading, combined with ManuscriptReady's own logic for converting Office Open XML into the app's internal document structure. All parsing happens locally; the file and its contents never leave your device. The app does not execute macros, scripts, or any embedded active content from the documents you import.

## Children's privacy

ManuscriptReady is a professional writing tool intended for adults. It does not knowingly collect information from anyone, including children under 13.

## Contact

Questions about this policy: **mcschweeet.appsupport@gmail.com**

## Changes to this policy

I will update this policy as ManuscriptReady evolves. The "Last updated" date above reflects the current version. Material changes will be reflected in the app's release notes.