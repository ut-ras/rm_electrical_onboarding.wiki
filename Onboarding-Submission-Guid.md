### Note, this is old, do not follow these directions for now

### 1. Open Git Bash, switch to `onboard` branch

![step1](https://github.com/user-attachments/assets/2fcb3552-d0de-45c9-b05f-a7c969a6cf52)

### 2. Pull most recent changes from github

![step2](https://github.com/user-attachments/assets/a155698e-23de-4fc3-a106-ac253d2e3cc8)

### 3. Create directory for your submission

![step3](https://github.com/user-attachments/assets/3eb68e72-965a-419f-a7ce-b6d7c6b5fd78)

### 4. Copy over files from other directory

Using a `*`, known as a "wildcard", allows you to use a command on multiple files. Ex: `*.txt` to act on all txt files in the working directory, or `projName.kicad_*` for all kicad-type files

![step4](https://github.com/user-attachments/assets/f2cbeb3e-e687-4e72-87e7-85f047dd7c60)

### 5. Add changes (new files in this case)

You can ignore the `LF will be replaced by CRLF the next time Git touches it` warning. This is a quirk of how Windows, Linux, and Mac OS use CRLF, LF, and CR respectively (different ASCII characters) to mark line endings in text. Git prefers the Linux style, but we are using it on Windows.

![step5](https://github.com/user-attachments/assets/d65602ba-88d2-4a98-913b-e5a3bd088896)

### 6. Commit changes

![step6](https://github.com/user-attachments/assets/72fd6470-77f2-44f1-b2db-cf016c97b23e)

### 7. Push!

![step7](https://github.com/user-attachments/assets/4f901d65-feb3-4e0e-885d-d9c47105029b)

### 8. Check changes via `git status`

`git remote update` has git check the `remote` repositories (This github repository here) for any changes. Running `git status` afterwards lets us check if anything has changed.

![step8](https://github.com/user-attachments/assets/a6bdaf6f-106b-4be1-a85d-ea53d0050a23)
