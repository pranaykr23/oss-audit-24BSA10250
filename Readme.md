Open Source Audit Project: Python

Student Name: Pranay Kumar
Registration Number: 24BSA10250
Selected Software: Python

Project Description

This project includes a collection of five Bash shell scripts developed as part of the Open Source Software (OSS) Capstone. All scripts were created and executed in an Ubuntu 24.04 environment running via WSL.

The main goal of this project is to demonstrate practical knowledge of Linux command-line operations, basic system auditing, and automation concepts while aligning with open-source principles.

Requirements

To run these scripts successfully, ensure the following conditions are met:

A Linux system based on Debian/Ubuntu (required for package management commands like dpkg)
Bash shell environment
Basic Linux utilities such as awk, grep, du, uname, and cut
No need for additional installations or external APIs
Setup Instructions

Before executing the scripts, assign execute permissions by running:

chmod +x *.sh
Script Details
Script 1: System Overview Display

File: 01_system_identity.sh
Purpose:
Displays essential system information such as OS details, uptime, logged-in user, and includes a short note referencing the GNU GPL license.

Execution:

./01_system_identity.sh

Script 2: Python Package Checker

File: 02_package_inspector.sh
Purpose:
Checks if Python 3 is installed using the system package manager. Based on the result, it uses a case structure to print a message about Python’s open-source ecosystem.

Execution:

./02_package_inspector.sh

Script 3: Storage and Access Analyzer

File: 03_disk_auditor.sh
Purpose:
Analyzes important system directories, including Python-related folders. It uses looping constructs to display directory sizes in a readable format along with user access permissions.

Execution:

./03_disk_auditor.sh

Script 4: Log Monitoring Tool

File: 04_log_analyzer.sh
Purpose:
Scans a given log file and counts occurrences of a specific keyword. It works with command-line inputs and defaults to predefined values if arguments are missing.

Execution Example:

./04_log_analyzer.sh /var/log/dpkg.log install

Script 5: Open Source Statement Creator

File: 05_manifesto_gen.sh
Purpose:
An interactive script that asks the user a few questions about open-source philosophy. It then generates a customized text file using the provided responses.

Execution:

./05_manifesto_gen.sh

(User input is required during execution)