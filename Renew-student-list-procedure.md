# Renew Student List Procedure

This command allows the user to clear students who are no longer enrolled in the baccalaureate program.

:warning: If you only want to update the list, it is better to use the `update_students_list` command.

## When to Use It

* * Use this command when the department provides a new list of students during the summer.
* * Execute this command some days **before** the integration invitations are sent.

## How to Use It

:warning: The student database will be wiped. No backup is **provided**.

1. Reboot the bot to clear all cached repositories.
2. Use the command:
    ```commandline
    python tools/renew_students_list.py tools/FILENAME.xlsx
    ```
3. Press `y` to acknowledge the risks.
4. Wait for the command to finish.

---