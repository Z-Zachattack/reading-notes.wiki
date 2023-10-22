## Topic of Discussion:
_Begin with a statement addressing why this topic matters as it relates to what you are studying in this module._

Today's topic is 'How to Use System Restore', which is self-explanatory. The reading assignment links to a Lifewire article under the same name. Interestingly, the title of the reading assignment is 'Backup Your System,' which is only tangentially related to the reading. The article is a quick read, well-sourced, and kept current with updates. At this time I do not have a 'title' to the module, but I imagine it is something like, `Basic Software Tools for Cyber-Professionals`. 

## Prompt Questions:
_Answer each and every question or prompt presented in the assignment above._
1. What is the purpose of the Windows System Restore tool?
     - To 'restore' your operating system to a previous state. This allows the user to return undue errors in the system registry, software, or driver settings to a known good condition.

2. How long does it usually take to use the System Restore tool in Windows?
- The timeline varies. According to the article 10-30 minutes, but all said 30 minutes is much more likely.

3. How do you start a System Restore from the command prompt?
- Open the Terminal:
`cmd` in the search bar, or searching for "Terminal"
   - Type `rstui.exe` in the terminal window and press `ENTER`. After this, you will see the System Restore window load, follow prompts as needed.
4. What options are available if System Restore does not fix the problem?
- It depends on the issue. 
   - If you are trying to recover non-system files (such as documents, pictures, and even many programs), data recovery software tools are available. 
                Usually, these must be installed before the file's deletion.
   - Also available is the 'recovery drive' program. It can recover whatever is put into it, such as old program files, documents, and system files.
   - Another option is to have a free sh install of Windows, either through the recovery drive or your purchased installation media.
   - There are many other options: Windows Update, running SFC, running DISM, deleting viruses, replacing bad hardware, or deleting poorly designed software.

## Summarize & Explain:
_If there are no questions provided, summarize and explain this topic via an analogy from your previous work or home experience._

This lesson explores the use cases of Window's System Restore, and how to use the software from Windows XP to Windows 11. Additionally, it 'helps' users find _**free***_ software to recover personal files. Interestingly, the article does not feel the need to inform the user about cloud saves and restore drives, and are included in the Windows experience.

There was a time I edited my system registry to change the default fonts/sounds and create a backend entrance to Windows XP. It was great, except Windows updated, and my regedit bricked the system. I was able to boot into Command Prompt and restore the system (mostly). However, I needed to back up all my files and do a fresh install anyway because I was sketched out with some weird behavior after the restore. When in doubt, fresh install for the win. Interestingly, I have found new installs a pain with Windows 10/11, as the installation drive kept producing errors last time I tried.

_***Free for basic functionality, but requires a license to use the advanced/desireable functions**_

## Things I want to know more about
_Make a section in your notes titled `Things I want to know more about`, and anytime a question arises in your mind, or something catches your curiosity, note it under this heading._

1.
