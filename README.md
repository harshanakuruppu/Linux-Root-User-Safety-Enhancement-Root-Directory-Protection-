Linux Root User Safety Enhancement – Custom rm Command Protection
Overview
To reduce the risk of accidental deletion of critical files from the Linux root directory (/), we will implement a custom rm command wrapper for the root user.
This enhancement adds an additional confirmation step when attempting to delete files directly located in the root directory.
Benefits
•	Prevents accidental deletion of critical system files. 
•	Provides additional confirmation before removing files from /. 
•	Maintains normal rm functionality for all other locations. 
•	Allows emergency bypass using the original system rm command. 

Implementation Steps
Step 1: 
Access the Root User Bash Configuration

Log in to the Linux server using the root account.
Open the root user's .bashrc configuration file:
nano /root/.bashrc

Step 2: Add the Custom rm Protection Function
Scroll to the bottom of the .bashrc file and add the following configuration:
rm() {
    local target

    for arg in "$@"; do

        # Check whether the target exists
        if [[ -e "$arg" ]]; then

            # Resolve absolute path
            target=$(realpath "$arg")

            # Check if the file is directly inside the root directory (/)
            if [[ "$(dirname "$target")" == "/" ]]; then

                echo "WARNING: You are attempting to delete a file from the ROOT directory:"
                echo "File: $target"

                for i in {1..3}; do
                    read -p "Are you absolutely sure? Confirmation ($i/3) [y/N]: " choice

                    if [[ ! "$choice" =~ ^[Yy]$ ]]; then
                        echo "Deletion cancelled."
                        return 1
                    fi
                done
            fi
        fi
    done

    # Execute the original rm command
    command rm "$@"
}

Step 3: 
Save and Apply Configuration Changes
Save the file and exit the editor.

For nano:
CTRL + O  → Save
ENTER     → Confirm filename
CTRL + X  → Exit
Apply the changes immediately:
source /root/.bashrc

Validation Testing
Test 1: Delete a Normal File
Create a test file:
touch /tmp/testfile.txt
Remove the file:
rm /tmp/testfile.txt
Expected result:
•	The file should be deleted normally. 
•	No additional confirmation should appear. 

Test 2: Delete a File From Root Directory
Create a test file:
touch /testfile.txt
Attempt deletion:
rm /testfile.txt
Expected result:
WARNING: You are attempting to delete a file from the ROOT directory:
File: /testfile.txt

Are you absolutely sure? Confirmation (1/3) [y/N]:
The deletion will only continue after three successful confirmations.

How the Protection Works
1. Absolute Path Resolution
The script uses:
realpath
to identify the complete file path.
Example:
rm ../../testfile.txt
will still be detected as:
/testfile.txt

2. Root Directory Detection
The script checks whether the file is directly located under /.
Example:
Protected:
/important-file.txt
Not affected:
/etc/config.conf
/var/log/file.log
/home/user/file.txt

3. Triple Confirmation
When deleting files directly under /, the user must confirm three times:
Confirmation (1/3)
Confirmation (2/3)
Confirmation (3/3)
Any response other than:
y
Y
will cancel the deletion.

Emergency Bypass
If an administrator needs to bypass this protection, use the original system command:
command rm <file>
or:
/bin/rm <file>
Example:
/bin/rm /testfile.txt
This will execute the standard Linux rm command without the safety wrapper.

Rollback Procedure
If the custom protection needs to be removed:
1.	Edit the root bash configuration: 
nano /root/.bashrc
2.	Remove the custom rm() function. 
3.	Reload the configuration: 
source /root/.bashrc

