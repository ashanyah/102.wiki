Readings: Command Line Interface
Below you will find some reading materials and videos that support today’s topic and the upcoming lecture.

Ashanyah Israel
1/26/23
SITE:
- https://www.lifewire.com/command-prompt-2625840

Reading
[Command Prompt: What it is and how to use it](https://www.lifewire.com/command-prompt-2625840)

What is the Command Prompt?
-Command Prompt is a [command line interpreter](https://www.lifewire.com/what-is-a-command-line-interpreter-2625827) application available in most Windows [operating systems](https://www.lifewire.com/operating-systems-2625912). It's used to execute entered [commands](https://www.lifewire.com/what-is-a-command-2625828). Most of those commands automate tasks via scripts and [batch files](https://www.lifewire.com/bat-file-2619796), perform advanced administrative functions, and troubleshoot or solve certain kinds of Windows issues.

Command Prompt is sometimes incorrectly referred to as "the DOS prompt" or as MS-DOS. Command Prompt is a Windows program that emulates many of the command line abilities available in MS-DOS, but it's not MS-DOS.
Cmd is also an abbreviation for many other technology terms like centralized message distribution, color monitor display, and common management database, but none of them have anything to do with Command Prompt.

Command Prompt is officially called Windows Command Processor, but it's also sometimes referred to as ​the command shell or cmd prompt, or even by its filename, cmd.exe.

How do I access the Command Prompt?
- Command Prompt is sometimes incorrectly referred to as "the DOS prompt" or as MS-DOS. Command Prompt is a Windows program that emulates many of the command line abilities available in MS-DOS, but it's not MS-DOS.
Cmd is also an abbreviation for many other technology terms like centralized message distribution, color monitor display, and common management database, but none of them have anything to do with Command Prompt.

C:\Windows\system32\cmd.exe

Yet another method for opening Command Prompt in some versions of Windows is through the [Power User Menu](https://www.lifewire.com/what-is-the-power-user-menu-2625968). However, you might see PowerShell there instead of Command Prompt depending on how your computer is set up. You can [switch between Command Prompt and PowerShell from the Win+X menu](https://www.lifewire.com/switch-command-prompt-and-powershell-on-the-win-x-menu-2626247).

Many commands can only be executed if you're [running the Command Prompt as an administrator](https://www.lifewire.com/how-to-open-an-elevated-command-prompt-2618088).

What are some of the most commonly used commands?
- How to Use Command Prompt
To use Command Prompt, you enter a valid [Command Prompt command](https://www.lifewire.com/list-of-command-prompt-commands-4092302) along with any optional parameters. Command Prompt then executes the command as entered and performs the task or function it's designed to perform in Windows.

For example, executing the following Command Prompt command in your Downloads folder would remove all [MP3s](https://www.lifewire.com/mp3-file-2622780) from that folder:

del *.mp3
Commands must be entered into Command Prompt exactly. The wrong [syntax](https://www.lifewire.com/what-is-syntax-2626014) or a misspelling could cause the command to fail or worse; it could execute the wrong command or the right command in the wrong way. A comfort level with [reading command syntax](https://www.lifewire.com/how-to-read-command-syntax-2618082) is recommended.

For example, executing the dir command will show a list of files and folders that exist at any specific location on the computer, but it doesn't actually do anything. However, change just a couple letters and it turns into the del command, which is how you delete files from Command Prompt!

Syntax is so important that with some commands, especially the delete command, adding even a single space can mean deleting entirely different data.

Here's an example where the space in the command breaks the line into two sections, essentially creating two commands where the files in the [root folder](https://www.lifewire.com/what-is-a-root-folder-or-root-directory-2625989) (files) are deleted instead of the files in the subfolder (music):

del C:\files\ music
The proper way to execute that command so as to remove files from the music folder instead is to remove the space so that the whole command is strung together correctly.

Don't let this scare you away from using Command Prompt commands, but definitely let it make you cautious.

What is Windows Power Shell?
- Windows PowerShell, an advanced command line interpreter available in recent Windows versions, supplements the command executing abilities available in Command Prompt. Windows PowerShell may eventually replace the Command Prompt in a future version of Windows.

What is Windows Terminal?
- [Windows Terminal](https://www.lifewire.com/windows-terminal-4779951) is another Microsoft-approved way of using Command Prompt and PowerShell within the same tool. In fact, Terminal has replaced Command Prompt in Windows 11.