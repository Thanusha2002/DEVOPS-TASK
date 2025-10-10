README.md — DevOps Assessment: Linux User Creation Bash Script
 Project Title:

Linux User Creation Automation Script

 Description:

This Bash script automates the creation and management of Linux users and groups based on an input text file.
Each line of the file follows the format:

username; group1,group2,...


The script:

Creates users and their personal primary groups.

Adds users to any listed secondary groups.

Sets up home directories with correct permissions.

Generates secure random passwords.

Logs all actions to /var/log/user_management.log.

Stores generated passwords securely in /var/secure/user_passwords.csv.

 Features:

Automatically creates missing groups.

Ignores blank lines and comments in the input file.

Handles existing users gracefully (updates group membership).

Securely stores passwords with restricted access (mode 600).

Detailed logs for every action performed.

 Input Format Example:
light; sudo,dev,www-data
idimma; sudo
mayowa; dev,www-data


Explanation:

light → username

sudo,dev,www-data → secondary groups

Each user automatically gets a personal group with the same name (e.g., light).

 Usage:

Give execute permission to the script

sudo chmod +x create_users.sh


Prepare your input file
Example file: users.txt

light; sudo,dev,www-data
idimma; sudo
mayowa; dev,www-data


Run the script (with sudo privileges)

sudo ./create_users.sh users.txt

 Output Files:
File Path	Description
/var/log/user_management.log	Detailed log of every action (user/group creation, password setup, etc.)
/var/secure/user_passwords.csv	Stores username and generated password (restricted access, mode 600)
 Security and Permissions:

/var/secure directory has permission 700 → only root can access.

/var/secure/user_passwords.csv has permission 600 → readable only by root.

Passwords are generated using openssl rand -base64 12.

 Error Handling:

Skips malformed or empty lines.

Skips creation if the user or group already exists, but ensures correct configuration.

Logs all warnings and errors in /var/log/user_management.log.

 Testing Checklist:
Step	Command	Expected Result
1	sudo ./create_users.sh users.txt	Script runs without errors
2	getent passwd username	User entry visible
3	getent group groupname	Groups created correctly
4	sudo cat /var/log/user_management.log	Logs all operations
5	sudo cat /var/secure/user_passwords.csv	Shows usernames and passwords
6	ls -l /var/secure/user_passwords.csv	File permission = -rw-------
 Technical Article:

A detailed explanation of the reasoning behind this implementation is available at:
 [Your Public Article Link Here (GitHub Gist or Blog)]

Example:

https://gist.github.com/yourusername/xxxxxxx

 Cleanup (Optional):

To remove all users created by the script (for testing):

sudo userdel -r light
sudo userdel -r idimma
sudo userdel -r mayowa

 Conclusion:

This project demonstrates automation in Linux user management — combining shell scripting, security best practices, and system logging.
It simplifies onboarding for new developers while maintaining a secure, auditable environment.
