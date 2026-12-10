# Everybody Got The Same Email

### Learning Objectives

- Understand what OSINT is and why attackers start there
- Find pages a website did not intend you to visit
- Read the hidden details stored inside a file
- Follow a username to the person behind it
- _McSkidy_ noticed how all the emails to everyone knew personal details about the person, which made the emails even more trustworthy.
- It seemed like someone they knew had sent it.
- To understand how the attacker got this info, _McSkidy_ had a guess about what might help her understand the possibilities better.
- She deduced by her intuition that the attacker got all this info from the open internet, from posts and other engagements that the people of Wareville made.
- She needed to see it for herself, so she thought, how about she imitates the hacker's moves and thinking? So now she is trying to work out how the attacker thought and how they got the info about the citizens of Wareville.

# Looking Up Wareville

### Nothing Was Stolen

-  `OSINT` stands for Open Source Intelligence.
- "Open source" here has nothing to do with software.
- It just means the information is out in the open and free for anyone to access.
- Looking up a company's staff page is OSINT.
- No hacking, no passwords, no laws broken. "_So they didn't steal anything to write those emails,_" she realises. "_They just did their homework._"
- She starts where anyone would start, with the town's own newspaper.

### The Town Notice Board

- Open Firefox on the AttackBox and go to `http://MACHINE_IP`.
- You will get this from your THM page.
- That is the public website for the Wareville Gazette, and it looks exactly like every small-town newspaper site you have ever seen.
- She found that the email, name and role of each team member is given openly in the OUR TEAM section of the paper.
- This alone is enough to make a phishing email for anyone in the Gazette's office.
- That is the thing about a staff page.
- Nobody publishing it is doing anything wrong; it is genuinely useful for readers.
- But an attacker reads it as a shopping list.
- Once you know that Wareville emails look like `firstname.lastname@gazette.thm`, you can reach anyone in the building without ever needing to be told their address.

### The Page Nobody Linked To

- Most websites have a file called `robots.txt` sitting at the root of the site.
- It is a polite note to search engines like Google, listing the pages the site owner would rather not have appear in search results.
- Two things to know about it.
    1. It is public, and you can read it just by visiting it.
    2. "Please don't index this" is not the same as "you can't go here". It is a note asking search engines to look away, and nothing more.
- Visit `http://MACHINE_IP/robots.txt` in the browser.
- You will get a short, plain text file.
- Read the line beginning `Disallow:`.
- That is a path on the website, and there is no link to it anywhere on the Gazette's pages.
- Type that path onto the end of `http://MACHINE_IP` in the address bar and press enter.
- The page loads perfectly.
- It was never hidden; it was just never linked, and someone assumed that was enough.

### The Report That Talks Too Much

- The hidden page has a document on it, an old annual report, free to download.
- Save it to the machine.
-  Every file quietly records information about itself, called `metadata`.
- A photo remembers the camera that took it, the date, and sometimes the exact GPS location.
- A document remembers the program that made it and, very often, the account name of the person who wrote it.
- None of this shows on screen when you open the file.
- It is written automatically, and almost nobody publishing a file knows it is in there.
- The tool for reading it is `exiftool`, and it is already installed on the AttackBox.
- Firefox saves downloads to `~/Downloads`, so switch to the AttackBox terminal and run `exiftool` followed by the path to the file.

```shell-session
root@attackbox:~# exiftool Downloads/WarevilleGazetteAnnualReport2025.pdf
ExifTool Version Number         : 12.76
File Name                       : WarevilleGazetteAnnualReport2025.pdf
File Size                       : 2.4 kB
File Type                       : PDF
[...]
Create Date                     : 2025:11:14 09:42:17+00:00
Creator                         : Microsoft Word
Producer                        : Microsoft Word
Title                           : The Wareville Gazette - Annual Report 2025
```

- The output above is trimmed. Run it yourself and look for the `Author` line.
- It is not a person's name.
- It is a username, the one whoever wrote this report uses to log in to their computer.

### One Name, Everywhere

- A username feels like a small thing to find. It is not.
- Hardly anyone invents a fresh username for every website they join.
- People pick a handle they like and reuse it for years, across social media, forums, gaming accounts, and work systems.
- So one username found in one place becomes a thread you can pull.
- Search for it everywhere and you start collecting the same person's accounts, one after another.
- There are tools that automate this, such as `Sherlock` and `WhatsMyName`, which check a single name against hundreds of sites at once.
- Take the username from the report and search for it on the Gazette site.
- It turns up on that unlinked page you found earlier, next to a real name, a job title, and a short personal bio the author wrote about themselves. "_So now I've got a name, a face, a job, an email address, and whatever they felt like sharing in their bio._" She sits back. "_That's a phishing email. That's exactly how you'd write one that works._"


    **ANS** 
    `robots.txt`
    `jfrostwood` `
    `Jamie Frostwood`

# What the Town Gave Away

- Nobody in Wareville did anything reckless. The Gazette published a staff page, because newspapers do.
- Someone uploaded an old report without thinking about what was buried inside it.
- Someone else used the same username they have used since school.
- Every one of those decisions was perfectly reasonable on its own.
- Together, they wrote the email that emptied the town.
- That is what makes OSINT different from the vulnerabilities covered later in the THM event.
- The only real defence is knowing what you are putting out in the first place, stripping the details out of files before publishing them, and treating anything posted online as out of your hands the moment it goes up.
