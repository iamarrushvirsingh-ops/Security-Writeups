# Introduction

- McSkidy's SOC has been pouring alerts for a long time, one of those alerts said **Confirmed unauthorised access** on **SleighTrack**!
- Someone has tampered with the elves' accounts and changed gift routes for 3 regions; if the situation isn't contained soon, Christmas deliveries would be thrown into chaos.
- As McSkidy investigated, she noticed that all compromised accounts had one thing in common: a terrible password.
    - Elf Frosty's password was `snowflake123`.
    - Elf Jingle had gone with `santa`.
    - Elf Tinsel, perhaps the most creative of the bunch, chose `wareville1`
- The immediate situation was contained by McSkidy, but the threat still persists. You now have to help Wareville by understanding what makes a password truly strong and making genuinely strong passwords for the elves and the others.

# What makes a password weak?

- A weak password is one that an attacker can guess or crack very easily without much effort.
- A weak password includes personal details like DOB, names, and other pattern-based passwords like `qwerty`; these types of passwords are called keyboard walk patterns.
- One of the weaknesses in passwords also comes from saving passwords in an insecure place like .txt files, notes, etc.

## How attackers get a password

|Attack Type|How It Works|What It Exploits|
|---|---|---|
|Brute Force|Tries every possible character combination systematically|Short passwords with limited character variety|
|Dictionary Attack|Tests a pre-built list of common words, phrases, and leaked passwords|Dictionary words, common substitutions, predictable patterns|
|Credential Stuffing|Reuses stolen username/password pairs across multiple services|Password reuse across accounts|


**ANS** 
	`Credential Stuffing
	`Keyboard walk pattern

# A Password Nobody Can Guess

- Some best practices to consider when building a strong password:
    1. It's long.
    2. It's hard to predict.
    3. Different passwords for different uses and applications.
- Make the password long; add more characters to it.
- Make the words and characters random so that no relation is established between the words and characters .
- Also add random special characters and numbers in between the password so that it gets complex and even harder to guess .
-  Predictable swaps like turning `password` into `P@ssw0rd!` don't fool modern cracking tools, because they try those substitutions automatically.
- Complexity is the finishing touch; length and randomness do the heavy lifting.

    **ANS**    
    `Length`

# Managing and Protecting Passwords

- One of the most prominent problems that McSkidy's investigation revealed was that elves were using the same password everywhere.
- If one site is breached, resulting in your password being leaked, then all the other subsequent sites where you used the same password would be open to access by attackers who have your breached password.
- The fix to this is a **Password Manager**.
- How does a password manager help:
    1. Reduce reuse
    2. Stronger password suggestions
    3. Increased security
    4. Convenience
    5. Autofill
- When using a password manager, all you need to do is remember 1 password, that is the master password, which you use to log in to your password manager account.

## Multi-factor authentication (MFA)

- Strong unique passwords offer better security, but they themselves have their limitations.
- A password, no matter how good, can be exposed due to things like a phishing link for a fake login page, or due to social engineering or other attacker techniques.
- MFA saves the day here; it is like an added layer of protection where you rely on some other way to authenticate you apart from your password, like a PIN, a passkey, another previously authenticated device, fingerprint, etc.

    **ANS** 
    `master password`

# Saving Wareville Passwords

- Do the tasks in the provided link in the room on THM.

    **ANS** 
    `THM{Ch3ckl1st_B34ts_H4ck3rs}`
    `THM{Y0ur_P0st5_4r3_Clu35}` 
    `THM{MFA_St0ps_Br34ch3s}`
