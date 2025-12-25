#!/usr/bin/env python3
"""
Daily File Backup
- Copies selected files into a backup folder
- Adds date to the backup filename
"""

import shutil, datetime, os

FILES_TO_BACKUP = ["notes.txt", "README.md"]
BACKUP_DIR = "backup"

def main():
    today = datetime.date.today().isoformat()
    os.makedirs(BACKUP_DIR, exist_ok=True)

    for filename in FILES_TO_BACKUP:
        if os.path.exists(filename):
            name, ext = os.path.splitext(filename)
            backup_name = f"{name}_{today}{ext}"
            backup_path = os.path.join(BACKUP_DIR, backup_name)
            shutil.copy2(filename, backup_path)
            print(f"Backed up {filename} -> {backup_path}")
        else:
            print(f"Skipped (not found): {filename}")

if __name__ == "__main__":
    main()
