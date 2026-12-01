# Welcome to AoC 2026

- The room explains the rules and prizes for users who are ranked highest by the end of 31 Dec 26.
- Ranking will be on the basis of the number of AoC rooms completed, and if 2 users have the same no. of rooms completed, ranking will be based on the least time taken to complete a room.
- There are many prizes for the winners like swag, certificates and subscriptions to THM Premium; prizes also include goodies and other fun stuff.
- The scope of the event is also defined in this room (only the machines provided in the room).

# How to use TryHackMe

- This is for first-time users who are new to TryHackMe.
- You can either use the AttackBox and run it in your browser or use OpenVPN to do the rooms through your own machine.
- Based on whether you have to access a machine or a link, the necessary information for you to act will be available in the room.
- If the lab needs you to connect through protocols like SSH and RDP, credentials for use will also be given in the same way.

# Join our community

- It gives you some options to join THM communities.

# Setting the scene

- In this section you are told about the different users on a machine and their privilege/access levels, how to disable suspicious users and how to check Event Viewer.
- The operating system sits between you and the hardware and tells it what to do.
- The OS being used on McSkidy's workstation is ElfOS, which has a very Christmassy vibe. It's very similar to Windows, so the examples in the rooms will be of Windows.
- The OS keeps a list of everyone who is allowed to use the machine.
- It also checks who you are, what your actions are and whether you are permitted to do them.
- You have to identify users that are showing as active even when they are on leave, so that you can identify the anomaly.

    **Ans:** 
    `Operating system`

# Keys to the workshop

- User accounts need a username and a password to log in, and each user account has its own files that are separated from the other users.
- Accounts don't cease to exist; they are always there even when not in use.
- Not all accounts are the same; they have different privilege levels, which are distributed based on the groups that the user is in:
    1. Administrator: The users in this group can manage other users, change system settings and download new software.
    2. Standard user: Users in this group can change and manage only their own files but can't change the system settings.
- There are some built-in user accounts in Windows, like Administrator and Guest.
## Checking the accounts
- The administrator has a tool called `Local Users and Groups`, which shows every account on the machine.
- You can open an account's properties to see:
    1. Account details and the option to disable the user's account.
    2. It also shows which group the user belongs to (admin or standard).
- Another tool that the admin has is `Event Viewer`; it has the logs of the users, which store their activity in the form of `Event IDs`.
- Some Event IDs that you should know:
    1. **4720** - shows that a user account was created
    2. **4624** - shows a successful account login

    **Ans:** 
    `Administrators` 
    `Event Viewer` 
    `4624`

# The Uninvited Guest

- This is a hands-on section where the View Site button needs to be clicked to open the workstation in split view.
- Click on the power button to start McSkidy's workstation and auto-enter the credentials.
## Steps to do
1. Use **Local Users and Groups** on the desktop to see all the accounts on the machine.
2. Click the **Groups** folder and double-click **Administrators** to see the accounts with admin access.
3. Use **Event Viewer** on the desktop and use the **Filter Current Log...** option to filter logs for Event ID `4720`. This will show you all accounts that were created. Note them.
4. Filter the logs again to check who was active last night by using Event ID `4624` (which denotes a login) and note all users here. (NOTE: Wareville emptied at **18:00 on 30 Nov** and McSkidy's own login was at **08:00 on 1 Dec**; anything in between happened last night.)
5. Now, to identify the fake user, check the emails and notice board to see who has informed in advance about their activity. Anyone who has unannounced activity will be considered the culprit.
6. Once you have identified who the user is, lock them out. If you try to lock out the wrong user, you will get a warning message pop-up, so don't worry about mistakes.

    **Ans:** 
    `vihari` 
    `buzz` 
    `THM{b3tt1_d4ngs_l0ck3d_0ut}`

That's all. Hope you found the walkthrough helpful! For suggestions and feedback, mail me at: `iamarrushvirsingh@gmail.com`
