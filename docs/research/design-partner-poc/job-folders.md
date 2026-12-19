# Job folders

| | |
|---|---|
| **Status** | In review |
| **Proof of concept version** | V2.17 |
| **Last reviewed** | 2026-12-18 |

The business keeps a folder for every job in shared file storage that syncs to its computers (OneDrive or SharePoint). The designers and production staff work from these folders. The proof of concept creates the folder and keeps part of it up to date.

## The folder

- **Name:** the quote's number and title, such as `1234 - Shopfront signage`. It can be edited, up to 130 characters, and is made safe for Windows (no reserved characters or names, no trailing dots).
- **Subfolders:**
    1. Survey & resource files
    2. Design & proofing
    3. Production

    Those three subfolders show the business's real stages. The proof of concept only writes to the first: survey photos, their marked-up versions, and files the customer supplied.
- **Creating it:** "Create and open job folder" on the quote or sales order. The business's root jobs folder is chosen once and remembered.

## Keeping it up to date

- Each time a survey is saved, the folder is updated automatically, as long as the folder exists and the browser still has permission. It never asks in the background.
- **A file a person has changed is never overwritten.** A file the proof of concept wrote is replaced only if it is unchanged since then, checked by its hash. Otherwise the new file is written alongside it as `(v2)`, `(v3)` and so on.
- A file is deleted only when its survey photo was deleted, the file is unchanged, and the match is certain. Otherwise it is kept, and reported as protected.
- After each update, a summary of files written, unchanged, versioned, deleted and protected.

## How it works

- It uses a browser feature only Chrome and Edge have: writing to a folder on the computer.
- In other browsers it falls back to downloading a ZIP of the folder.
- To open the folder in File Explorer, each computer needs a small helper program installed; otherwise the user copies the folder's path.

## Rules worth keeping

- The folder name and structure follow the business's own convention.
- Never overwrite or delete a file a person may have changed.

## Raised by this page

- Open question [26](../../engineering/requirements/open-questions.md) (job folders and file storage).
- Decision [#66](https://github.com/signboard-works/signboard/issues/66): when to plan job folders.
