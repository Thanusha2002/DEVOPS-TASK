Introduction:
Managing users manually on a Linux system can become time-consuming when dealing with multiple developers. To address this, I created a Bash script (create_users.sh) that automates the process of creating users, assigning groups, and securely managing credentials.
This article explains the logic behind the script step by step.
— -
=>Problem Statement
The company hires new developers regularly.
Each developer needs a personal group (same name as username).
They may also belong to multiple additional groups.
Passwords must be randomly generated and securely stored.
All actions must be logged for auditing.
— -
=>Key Features of the Script
1. Reads usernames and groups from a file
Example input file:
light; sudo,dev,www-data
idimma; sudo
mayowa; dev,www-data
2. Creates personal groups automatically
Each user has a group matching their username (best practice in Linux).
3. Handles multiple groups per user
Users are added to all listed groups. Missing groups are created on the fly.
4. Generates secure random passwords
Uses openssl rand -base64 12 to generate strong 12-character passwords.
5. Securely stores passwords
Passwords are written to /var/secure/user_passwords.csv with chmod 600 to restrict access.
6. Logs all actions
Every event (user creation, group addition, errors) is recorded in /var/log/user_management.log.
7. Error handling
Skips existing users and logs warnings.
Skips existing groups.
Validates input file and root privileges.
— -
=>Script Walkthrough
1. Setup
Checks root privileges ($EUID).
Ensures log and secure password file exist.
2. Processing Input File
Reads line by line.
Splits username and groups using ;.
Removes whitespace for clean parsing.
3. User and Group Creation
Creates personal group.
Creates user with useradd -m -g.
Adds user to extra groups (usermod -aG).
4. Password Handling
Generates random password.
Assigns it with chpasswd.
Stores it securely.
5. Permissions
Sets /home/username to 700 for security.
— -
*Why This Approach?
Idempotency: Running the script multiple times won’t break the system.
Security-first: Strong passwords + restricted file permissions.
Auditing: Full logs for traceability.
Scalability: Can handle any number of users and groups.
— -
*Example Run
sudo bash create_users.sh employees.txt
Logs: /var/log/user_management.log
Passwords: /var/secure/user_passwords.csv
— -
#Conclusion
This script automates the repetitive task of user creation in Linux, ensuring security, consistency, and efficiency. It’s a practical solution for SysOps and DevOps engineers managing teams at scale
