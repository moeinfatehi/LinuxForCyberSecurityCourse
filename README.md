# Linux for Cyber Security Course

Welcome to the "Linux for Cyber Security Course" repository. This course is designed to introduce students to the world of Linux with a specific focus on its application in cybersecurity. Through this course, students will gain foundational knowledge of Linux, its distributions, and security features, while also learning to manage and secure Linux environments effectively.

## How to Use This Course

Every module directory holds the same four things. `Lectures/` is the written material and the place to start. `Assignments/` holds the practical tasks, and the solution write-ups sit in that same folder, beside the assignment text they answer. `Resources/` collects further reading for the topic.

Attempt an assignment before you open its solution. The write-ups explain the reasoning behind each step rather than handing you a list of commands to paste, so they are worth a great deal more once you have already wrestled with the problem yourself.

The quiz is in the `quiz/` folder: 113 multiple-choice questions covering the course, available in both English ([`quiz/quiz.md`](quiz/quiz.md)) and Persian ([`quiz/quiz-fa.md`](quiz/quiz-fa.md)), question for question the same in either language. The answer key is [`quiz/key.md`](quiz/key.md). One thing to know before you start: in both question files the correct answer is currently printed in bold inline, so if you want to test yourself cold, cover the options as you read or work from a copy with the bolding stripped out.

For each module the order that works best is: read the lectures, attempt the assignment, compare your approach against the solution, then answer that module's quiz questions. The module reference table below gives each module's question range.

The course was written around Ubuntu, and its commands and file paths assume it. Do the assignments in a disposable virtual machine rather than on a machine you rely on — several of them change system configuration, including bootloader, firewall and sudo settings.

## Course Structure

This repository is organized to follow the course structure, with each major topic represented as a directory containing further resources, lecture notes, and assignments.

### Modules

1. **Introduction to Linux**
   - [History of Linux](01_Introduction_to_Linux/Lectures/01_History_of_Linux.md)
   - [Philosophy of Free Software](01_Introduction_to_Linux/Lectures/02_Philosophy_of_Free_Software.md)
   - [Overview of Linux Distributions](01_Introduction_to_Linux/Lectures/03_Overview_of_Linux_Distributions.md)
   - [Real-World Applications](01_Introduction_to_Linux/Lectures/04_Real-World_Applications.md)

2. **System Installation and Architecture**
   - [Installing Ubuntu](02_System_Installation_and_Architecture/Lectures/01_Installing_Ubuntu.md)
   - [Understanding Linux Architecture](02_System_Installation_and_Architecture/Lectures/02_Understanding_linux_Architecture.md)
   - [Secure Installation Practices](02_System_Installation_and_Architecture/Lectures/03_Secure_Installation_Practices.md)
   - [Understanding the Linux Filesystem Hierarchy](02_System_Installation_and_Architecture/Lectures/04_Understanding_the_Linux_Filesystem_Hierarchy.md)

3. **Boot Process and Security**
   - [BIOS and UEFI](03_Boot_Process_and_Security/Lectures/01_BIOS_and_UEFI.md)
   - [GRUB and Bootloaders](03_Boot_Process_and_Security/Lectures/02_GRUB_and_Bootloaders.md)
   - [Kernel Loading and Init Process](03_Boot_Process_and_Security/Lectures/03_Kernel_Loading_and_Init_Process.md)
   - [Security in the Boot Process](03_Boot_Process_and_Security/Lectures/04_Security_in_the_Boot_Process.md)

4. **Command Line Mastery**
   - [Basic to Advanced Command Line Operations](04_Command_Line_Mastery/Lectures/01_Basic_to_Advanced_Command_Line_Operations.md)
   - [File and Directory Management](04_Command_Line_Mastery/Lectures/02_File_and_Directory_Management.md)
   - [Introduction to Shell Scripting for Automating Tasks](04_Command_Line_Mastery/Lectures/03_Introduction_to_Shell_Scripting_for_Automating_Tasks.md)

5. **Networking and Firewalls**
   - [Networking Basics and Advanced Configuration](05_Networking_and_Firewalls/Lectures/01_Networking_Basics_and_Advanced_Configuration.md)
   - [Configuring and Securing Firewalls](05_Networking_and_Firewalls/Lectures/02_Configuring_and_Securing_Firewalls.md)
   - [Setting Up Secure Remote Connections (SSH, OpenVPN)](05_Networking_and_Firewalls/Lectures/03_Setting_Up_Secure_Remote_Connections.md)

6. **User and Permission Management**
   - [User and Group Management Strategies](06_User_and_Permission_Management/Lectures/01_User_and_Group_Management_Strategies.md)
   - [Implementing and Managing File Permissions](06_User_and_Permission_Management/Lectures/02_Implementing_and_Managing_File_Permissions.md)
   - [Secure Configuration of Sudo and User Privileges](06_User_and_Permission_Management/Lectures/03_Secure_Configuration_of_Sudo_and_User_Privileges.md)

7. **Package and Software Management**
   - [Introduction to Package Management](07_Package_and_Software_Management/Lectures/01_Introduction_to_Package_Management.md)
   - [Managing Packages with APT](07_Package_and_Software_Management/Lectures/02_Managing_Packages_with_APT.md)
   - [Managing Packages with RPM](07_Package_and_Software_Management/Lectures/03_Managing_Packages_with_RPM.md)
   - [Installing Software from Source](07_Package_and_Software_Management/Lectures/04_Installing_Software_from_Source.md)
   - [Secure and Up-to-Date Software Environments](07_Package_and_Software_Management/Lectures/05_Secure_and_Up-to-Date_Software_Environments.md)

8. **Scheduled Tasks and Process Management**
   - [Configuring Cron Jobs and At Tasks](08_Scheduled_Tasks_and_Process_Management/Lectures/01_Configuring_Cron_Jobs_and_At_Tasks.md)
   - [Managing Processes with `ps`, `top`, `htop`, and `kill`](08_Scheduled_Tasks_and_Process_Management/Lectures/02_Managing_Processes_with_ps_top_htop_and_kill.md)

9. **System Monitoring and Logs**
   - [Understanding System Monitoring Tools](09_System_Monitoring_and_Logs/Lectures/01_Understanding_System_Monitoring_Tools.md)
   - [Log Management with Syslog and Logrotate](09_System_Monitoring_and_Logs/Lectures/02_Log_Management_with_syslog_and_logrotate.md)
   - [Analyzing and Searching Logs](09_System_Monitoring_and_Logs/Lectures/03_Analyzing_and_Searching_Logs.md)

10. **Linux Hardening and Network Security**
   - [Introduction to Linux Security Fundamentals](10_Linux_Hardening_and_Network_Security/Lectures/01_Introduction_to_Linux_Security_Fundamentals.md)
   - [System Hardening Strategies](10_Linux_Hardening_and_Network_Security/Lectures/02_System_Hardening_Strategies.md)
   - [Filesystem and Data Encryption](10_Linux_Hardening_and_Network_Security/Lectures/03_Filesystem_and_Data_Encryption.md)
   - [Basic Network Security](10_Linux_Hardening_and_Network_Security/Lectures/04_Basic_Network_Security.md)
   - [Introduction to Security Tools and Best Practices](10_Linux_Hardening_and_Network_Security/Lectures/05_Introduction_to_Security_Tools_and_Best_Practices.md)
   - [Practical Security Enhancements](10_Linux_Hardening_and_Network_Security/Lectures/06_Practical_Security_Enhancements.md)

### Module Reference

The same ten modules at a glance. Solution write-ups sit beside the assignment text in each module's `Assignments/` folder; where a module shows fewer solutions than assignments, the remaining ones are still to be written.

| Module | Lectures | Assignments | Solutions | Quiz Questions |
| --- | ---: | ---: | --- | --- |
| [01 · Introduction to Linux](01_Introduction_to_Linux/README.md) | 4 | 2 | None yet | [1–10](quiz/quiz.md) · [Persian](quiz/quiz-fa.md) |
| [02 · System Installation and Architecture](02_System_Installation_and_Architecture/README.md) | 4 | 3 | 2 (Assignments 2 and 3) | [11–24](quiz/quiz.md) · [Persian](quiz/quiz-fa.md) |
| [03 · Boot Process and Security](03_Boot_Process_and_Security/README.md) | 4 | 3 | None yet | No quiz questions cover this module yet |
| [04 · Command Line Mastery](04_Command_Line_Mastery/README.md) | 3 | 4 | All 4 | [25–35](quiz/quiz.md) · [Persian](quiz/quiz-fa.md) |
| [05 · Networking and Firewalls](05_Networking_and_Firewalls/README.md) | 3 | 3 | All 3 | [36–44](quiz/quiz.md) · [Persian](quiz/quiz-fa.md) |
| [06 · User and Permission Management](06_User_and_Permission_Management/README.md) | 3 | 4 | All 4 | [45–53](quiz/quiz.md) · [Persian](quiz/quiz-fa.md) |
| [07 · Package and Software Management](07_Package_and_Software_Management/README.md) | 5 | 4 | All 4 | [54–63](quiz/quiz.md) · [Persian](quiz/quiz-fa.md) |
| [08 · Scheduled Tasks and Process Management](08_Scheduled_Tasks_and_Process_Management/README.md) | 2 | 3 | All 3 | [64–74](quiz/quiz.md) · [Persian](quiz/quiz-fa.md) |
| [09 · System Monitoring and Logs](09_System_Monitoring_and_Logs/README.md) | 3 | 3 | 2 (Assignments 1 and 2) | [75–93](quiz/quiz.md) · [Persian](quiz/quiz-fa.md) |
| [10 · Linux Hardening and Network Security](10_Linux_Hardening_and_Network_Security/README.md) | 6 | 4 | None yet | [94–113](quiz/quiz.md) · [Persian](quiz/quiz-fa.md) |
| **Total** | **37** | **33** | **22** | **113** |

## Getting Started

To get started with the course, clone this repository and navigate to each module directory to access the respective contents, which include:

- **Lectures**: Detailed markdown files or slides for each subtopic.
- **Assignments**: Practical tasks and projects designed to enhance learning and application of topics covered.
- **Resources**: Additional resources like links to further readings, videos, and official documentation.

## Contributing

Contributions to the course are welcome. If you have suggestions for improvements or additional content, please submit a pull request or create an issue.

## License

This course and all associated content are licensed under the GNU General Public License v3.0, reflecting our commitment to free and open-source software education.

## Contact

For more information or queries regarding the course, please [create an issue](https://github.com/moeinfatehi/LinuxForCyberSecurityCourse/issues) in this repository.