[PhotoFinder_User_Manual.txt](https://github.com/user-attachments/files/36034896/PhotoFinder_User_Manual.txt)
================================================================================
                    PHOTO FINDER - USER MANUAL
================================================================================
Version: 1.0.0
Publisher: Sri Photo Finder
Operating System: Windows (also works on Mac/Linux)
--------------------------------------------------------------------------

TABLE OF CONTENTS
-----------------
1.  What Is Photo Finder?
2.  Main Benefits
3.  Key Features at a Glance
4.  Installation (For Clients)
5.  First Launch & Activation
6.  Adding Drives / Folders to Scan
7.  Searching Your Index
8.  The Right-Side Preview Panel
9.  Custom File Formats (Contains Filter)
10. Background Auto-Scheduler (Every 30 Minutes)
11. Customizing Events & Categories
12. Saving Notes on Folders
13. Opening Files & Folders
14. Frequently Asked Questions
15. File Locations & Privacy
16. Support & Copyright

================================================================================
1. WHAT IS PHOTO FINDER?
================================================================================

Photo Finder is a desktop application that helps you find any photo job folder
or file in seconds. It is built for photographers, studios, and anyone who
stores large numbers of photo shoots, events, and design jobs across one or
more drives.

Instead of browsing through endless folders in Windows Explorer, Photo Finder:

  * Scans the drives or folders you choose and remembers them in a small local
    index (a database file on your computer).
  * Lets you search by folder name, year, event type (wedding, birthday, etc.),
    album size, or file type found inside a folder.
  * Shows a live preview of what is inside any selected folder — thumbnails for
    photos, file-type icons for documents and designs.
  * Can re-scan your drives automatically in the background so the index stays
    up to date without you lifting a finger.

IMPORTANT: Photo Finder is READ-ONLY. It never moves, renames, or deletes your
photos or any other files. It only reads file and folder names to build its
index.

================================================================================
2. MAIN BENEFITS
================================================================================

  * FIND FOLDERS IN SECONDS — Search across all your indexed drives at once,
    instead of clicking through folders one by one.
  * SEARCH EVEN WHEN DRIVES ARE UNPLUGGED — The index remembers what was on each
    drive. External disks that are not connected show up in grey so you know
    which drive to plug in.
  * NEVER LOSE A JOB — Search by partial names, rough years, or event types.
    Typos and spelling variants are smoothed over automatically.
  * SEE WHAT'S INSIDE BEFORE OPENING — The preview panel shows thumbnails and
    file icons for every selected folder.
  * KEEPS ITSELF CURRENT — A background scheduler re-scans your drives every
    30 minutes so newly added work shows up automatically.
  * PRIVATE & LOCAL — Everything is stored on your own computer. No uploads,
    no cloud account, no internet required after installation.
  * LICENSE-CONTROLLED — Each copy is locked to one computer via an activation
    key, so you control how many installations are in use.

================================================================================
3. KEY FEATURES AT A GLANCE
================================================================================

  SEARCH
    - By folder or file name (partial matches OK)
    - By year (from folder name or file date)
    - By event type (Wedding, Nikkah, Birthday, Drone, Function, etc.)
    - By file type found inside a folder (JPEG, PNG, PDF, Word, Excel, etc.)
    - By custom note words you saved on a folder

  INDEX
    - Add any number of drives or folders (local, external, network)
    - Folders and optional individual photo files are indexed
    - Index survives drive disconnects (search still works, shows "offline")

  PREVIEW PANEL (right side of search screen)
    - Real picture thumbnails: JPG, JPEG, PNG, BMP, GIF, WEBP, TIF, TIFF
    - Coloured file-type icons: Word, Excel, PDF, Illustrator, PSD, RAW, Video
    - Folder icons for sub-folders
    - Double-click any tile to open the file or folder in Windows
    - Shows up to 48 items (folders first, then newest files first)
    - Scrollable list with a summary header (e.g., "62 files · 2 folders")

  CUSTOM FILE FORMATS
    - Add your own file extensions (e.g., .ai, .docx, .xlsx, .pdf)
    - Give each a display label (e.g., Illustrator, Word, Excel, PDF)
    - The "Contains" dropdown and column update automatically
    - Untracked files are grouped as "Other"

  BACKGROUND SCHEDULER
    - Auto re-scans all indexed drives every 30 minutes
    - Runs on a background thread — UI never freezes
    - Never starts two scans at once (overlap prevention)
    - Errors are logged silently, never shown as pop-ups

  ACTIVATION
    - Each computer gets a unique machine code
    - You issue an activation key per computer (using KeyGen.exe)
    - Key is tied to that specific Windows/Mac installation

================================================================================
4. INSTALLATION (FOR CLIENTS)
================================================================================

You (the supplier) give the client ONE file:

    PhotoFinder-Setup.exe

Steps for the client:

  1. Double-click PhotoFinder-Setup.exe.
  2. Click Install. No administrator password is required.
  3. The app installs for the current user only, in:
         %LOCALAPPDATA%\Programs\PhotoFinder
  4. Photo Finder appears in the Start Menu and on the Desktop.
  5. To remove it later: Settings > Apps > Photo Finder > Uninstall, or use
     Start Menu > Uninstall Photo Finder.

If you prefer not to install, you can also run the portable file directly:

    PhotoFinder.exe

(double-click it — no installation needed).

================================================================================
5. FIRST LAUNCH & ACTIVATION
================================================================================

The first time Photo Finder opens on a computer:

  1. An "Activate Photo Finder" window appears.
  2. It shows a machine code, for example:
         K7F2-9QWX-3B4R-PLMZ
     This code is unique to that computer. It is safe to send by WhatsApp or
     email — it does not reveal any private hardware information.
  3. The client sends you that code.
  4. You open KeyGen.exe (PRIVATE — keep this on your own computer only),
     paste the code, click "Generate activation key", copy the result, and
     send it back to the client.
  5. The client pastes the key into the app and clicks "Activate".
  6. The computer is now activated permanently (until Windows is reinstalled or
     the disk is moved to another PC).

If the client does not activate, the app will not open beyond the activation
screen.

================================================================================
6. ADDING DRIVES / FOLDERS TO SCAN
================================================================================

Before you can search, Photo Finder needs to know which drives or folders hold
your photos.

  1. Click the button "Drives & Scan…" (top toolbar).
  2. A window lists the drives it found (C:, D:, E:, etc.) and any folders you
     have added before.
  3. Click one or more drives/folders to select them (Ctrl+click for multiple,
     Shift+click for a range).
  4. Or click "Browse for another folder…" to pick any folder.
  5. Click "Add selected and scan".
  6. Photo Finder reads the names of every folder (and optionally every photo
     file) inside those locations and saves them to its index.

Checkbox: "Also index every single photo file by name"

  - Unchecked (default): Only folders are indexed. Fast and small index.
  - Checked: Every photo file is also indexed by name so you can find a
    specific image file directly. Slower and makes the index bigger.

Re-scanning:

  - "Re-scan selected": Re-scan only the folders you have selected in the list.
  - "Re-scan all": Re-scan every added drive/folder.
  - Re-scan after you add new photo jobs so they become searchable.

Note: Scanning only READS file and folder names. Your photos are never changed,
moved, or deleted.

================================================================================
7. SEARCHING YOUR INDEX
================================================================================

Once at least one drive is indexed:

  1. Click in the "Search" box at the top.
  2. Type a word or part of a name (e.g., "ramesh", "wedding", "krishnapuram").
  3. Results appear instantly as you type.

You can combine the search text with filters:

  - Year: Pick a year from the dropdown (e.g., 2023).
  - Event: Pick an event type (e.g., Wedding, Birthday).
  - Contains: Pick a file type found inside folders (e.g., PDF, JPEG, Word).

Example: Search "ramesh" with Year = 2023 and Contains = PDF will show only
2023 folders that mention "ramesh" and contain at least one PDF file.

Grey text next to a folder name means that drive is not connected right now.
You can still see it in the results, but you must plug the drive in to open it.

================================================================================
8. THE RIGHT-SIDE PREVIEW PANEL
================================================================================

When you click a folder in the search results, the right-hand panel shows what
is inside that folder:

  * Pictures (JPG, JPEG, PNG, BMP, GIF, WEBP, TIF, TIFF) appear as real
    thumbnails so you can recognize the shoot at a glance.
  * Documents and designs (Word, Excel, PDF, Illustrator, PSD, RAW, Video)
    appear as coloured file-type icons with the file name.
  * Sub-folders appear as folder icons.
  * Folders are shown first, then the newest files.

The header tells you how many items there are, for example:

    62 files · 2 folders · showing first 48

Double-click any tile to open that file or folder in the default Windows
program (for example, a PDF opens in your PDF viewer; a folder opens in
Explorer).

If the drive is unplugged, the panel tells you so instead of hanging.

================================================================================
9. CUSTOM FILE FORMATS (CONTAINS FILTER)
================================================================================

Photo Finder can detect specific file types inside each folder and show them in
the "Contains" column and filter dropdown.

  1. Click "Customize Events & Categories…" on the search screen.
  2. The second section is titled "Custom File Formats".
  3. You will see:
       - File extension input box
       - Display label input box
       - Buttons: Add / Modify / Update selected / Delete selected

To add a format:

  1. Type the extension (with or without the dot, e.g. .pdf or pdf).
  2. Type the label to show (e.g. PDF).
  3. Click Add.

The extension is saved without the dot. The next time you re-scan a drive,
folders containing files with that extension will show the label in the
"Contains" column, and the label appears in the Contains dropdown.

The dropdown always starts with "All" (default), then lists every label you
added (for example: All, JPEG, PNG, TIFF, HEIC, RAW, PSD, Video, Illustrator,
Word, Excel, PDF). Files whose extensions are not in your list are grouped as
"Other". "Other" only appears in the dropdown if the index actually contains
untracked files.

Changes take effect on the NEXT scan of a drive. Already-indexed folders keep
their old labels until you re-scan that drive.

================================================================================
10. BACKGROUND AUTO-SCHEDULER (EVERY 30 MINUTES)
================================================================================

Photo Finder automatically keeps your index current:

  * The first automatic scan starts 30 minutes after the app launches.
  * After that, it re-scans every indexed drive every 30 minutes.
  * It runs entirely on a background thread, so searching and opening folders
    remain fully responsive while it works.
  * A new scan never starts if the previous background scan is still running
    (overlap prevention).
  * If a scan takes longer than 30 minutes, that tick is skipped and the next
    one fires on schedule.
  * Drives that are unplugged are skipped silently and retried next time.
  * Any errors are written silently to a log file at:
        PhotoFinder\background_scan.log
    No pop-up ever interrupts you.

You can still scan manually at any time using "Drives & Scan…". Manual and
automatic scans work side by side without interfering with each other.

================================================================================
11. CUSTOMIZING EVENTS & CATEGORIES
================================================================================

Click "Customize Events & Categories…" to manage the event types shown in the
Event filter.

  - Event types: Add words like "wedding", "marriage", "nikkah" and assign them
    a label like "Wedding" or "Nikkah". First match wins, so put specific words
    before general ones.
  - Changes to events apply immediately to your whole index — no re-scan needed.
  - Custom File Formats (see section 9) are edited in the same window.

================================================================================
12. SAVING NOTES ON FOLDERS
================================================================================

You can attach a private note to any folder in the results:

  1. Select a folder in the search results.
  2. In the "Selected" area at the bottom, type words into the "Note" box.
  3. Click "Save note".

The note is stored in the index, so you can find that folder later by searching
for words from the note. For example, if you note "outdoor pre-wedding shoot",
you can find it later by searching "outdoor" or "pre-wedding".

================================================================================
13. OPENING FILES & FOLDERS
================================================================================

  - Double-click a folder name in the results list, OR click "Open folder" in
    the Selected area, to open that folder in Windows Explorer.
  - Double-click a tile in the preview panel to open that specific file in its
    default program (PDF in your PDF reader, JPG in your photo viewer, etc.).
  - Click "Copy path" to copy the folder's full path to the clipboard.

If a drive is not connected, the result appears in grey and you will be told to
plug the drive in before you can open it.

================================================================================
14. FREQUENTLY ASKED QUESTIONS
================================================================================

Q: Does Photo Finder move or delete my photos?
A: No. It is strictly read-only. It only reads file and folder names.

Q: Can I search while an external drive is unplugged?
A: Yes. The index remembers what was on each drive. Unplugged drives show up
in grey so you know which one to connect.

Q: How many drives can I add?
A: As many as you like — local disks, external USB drives, and network
locations can all be added.

Q: Do I need an internet connection?
A: No. After installation and activation, everything works offline on your
computer.

Q: What if I reinstall Windows or move the disk to another PC?
A: The activation key is tied to that specific computer installation. You will
need a new activation key after a Windows reinstall or disk move.

Q: Can I run Photo Finder without installing?
A: Yes — PhotoFinder.exe is portable. Just double-click it.

Q: Where are errors from the background scheduler stored?
A: In PhotoFinder\background_scan.log next to the index database. It never
shows pop-ups.

================================================================================
15. FILE LOCATIONS & PRIVACY
================================================================================

Index database:     %USERPROFILE%\PhotoFinder\index.db
License file:       %USERPROFILE%\PhotoFinder\license.dat
Background log:     %USERPROFILE%\PhotoFinder\background_scan.log
Install folder:     %LOCALAPPDATA%\Programs\PhotoFinder

All data stays on your computer. Photo Finder does not upload anything, does
not create accounts, and does not require internet access after installation.

================================================================================
16. SUPPORT & COPYRIGHT
================================================================================

Photo Finder © Sri Photo Finder. Version 1.0.0.

The KeyGen.exe and keygen.py files are PRIVATE tools used only by you (the
supplier) to generate activation keys for clients. Never give KeyGen.exe or
keygen.py to a client — anyone who has them can activate unlimited copies.

For reinstallation, rebuild, or licensing questions, contact your supplier.

================================================================================
END OF MANUAL
================================================================================
