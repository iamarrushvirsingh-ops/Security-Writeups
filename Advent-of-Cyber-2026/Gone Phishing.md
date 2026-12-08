
# Home Alone in Wareville

- A phishing email was sent to the entire town.
- The people of the town believed it, because it contained an irresistible offer, a fully paid December holiday, and overnight the town left, everyone, from hospital staff to the policemen, all of them.
- In this room you will learn how to spot phishing links by only using your eyes.
# Why Phishing Works

- Between 2013 and 2015, [Google and Facebook wired more than 120 million dollars](https://www.justice.gov/usao-sdny/pr/lithuanian-man-sentenced-5-years-prison-theft-over-120-million-fraudulent-business) to a man in Lithuania. He never touched their firewalls or their security teams.
- He registered a company in Latvia under the same name as Quanta Computer, a real hardware supplier both firms already paid millions to, then emailed invoices to the staff who paid that supplier's bills, backed by forged contracts and letters carrying counterfeit corporate stamps.
- The paperwork looked expected, so it got paid.
- If a routine payment request can walk past two of the most defended companies on the planet, what chance did an ordinary resident of Wareville ever have?
- Phishing is a form of social engineering that attempts to hack a person's judgement instead of trying to bypass or attack a system.
- It comes in many forms, most commonly links, emails and SMS, where the phishing message tries to impersonate a trusted authority and, posing as them, tries to get things done by you, so that the attacker can use them to their advantage.
- Like getting an OTP, getting the target to click a malicious link, or getting your password through a fake login portal.
### The Levers That Moved a Whole Town

- To make a phishing email convincing, hackers pull some predictable psychological levers.
- The Wareville email pulled 3 at once :
    1. **Authority**: it claimed to come from the reader's own employer.
    2. **A tempting offer**: a fully paid December off.
    3. **Urgency**: act now, before the offer disappears. (A form of scareware - a social eng technique)
- Stack authority, reward, and urgency together and even a careful reader feels the pull. The residents of Wareville were not foolish. They were human, and the email was engineered for exactly that.

### Why Scale No Longer Gives It Away

- For a long time the giveaway of a scam/phishing email used to be its sameness, the same email sent to everybody, which made it easily identifiable as a scam.
- But with the introduction of AI into the picture, that evaluation no longer holds, as by leveraging AI, attackers can make multiple personalized emails on a large scale.
- Every campaign follows the same short lifecycle: ![[Pasted image 20261208234827.png]]

- There are established technologies working all the time in the background to catch fake emails and spam and filter them out, but they aren't perfect, and with the growing abilities of AI, it's getting harder and harder for everyone to differentiate between genuine and fake emails.

    **ANS**
    `social engineering` 
    `urgency` 
    `people`

# Reading the Red Flags

- In March 2016, a senior staffer on a [US presidential campaign opened an email](https://edition.cnn.com/us/2016-presidential-campaign-hacking-fast-facts) that looked like a routine Google security alert.
- It warned that someone had used his password and urged him to change it right away through the button in the message.
- The email was spotted. It was forwarded to the campaign's own help desk, which replied that the email was legitimate.
- The aide who wrote that reply later said he had meant to type _illegitimate_.
- On that clearance the button was clicked, a password went into a lookalike login page, and those private Gmail messages ended up published for the world to read.
- The check happened; it just went to the wrong answer. The attackers did not break Google. They persuaded a busy person to hand over the key.
- In the previous task we saw that phishing works by pulling on authority, a tempting offer, and urgency.
- Those levers leave fingerprints. When an attacker fakes your employer, rushes you, and dangles a prize, the message has to cut corners somewhere.
- Those corners are the **red flags**. Learn the five below and you can read a phish the way McSkidy did.
	**1. Real sender versus display name.**
		- Anyone can change their display name to a trusted authority like `company-name+Hr`. - But the real check lies in the sender's address. 
		- Click on the sender's name and check their address; if it's not an official organisational email, then that's your first red flag.
	**2. Lookalike domains.**
		- Attackers register domains that resemble the real one at a glance.
		- Compare `wareville.thm` against `wareviIle.thm`, which swaps the lowercase `l` for a capital `I`. 
		- Others add words or drop a letter. 
		- They are lookalike domains built to survive a quick glance, but anyone paying attention will spot them easily. 
	**3. Masked links.** 
		-  The blue text you see is not necessarily the address you visit. 
		- A button reading "Confirm my holiday" can point anywhere.
		- These are called hyperlinks and can have different display names and redirecting addresses. 
	**4. Urgency and pressure.** 
		-"Act today or lose your paid December off."
		 - Real and genuine emails from organisations rarely show such a sense of urgency that makes you act in under 5 minutes.
		 - These types of phishing emails that make you act with a sense of urgency are called scareware. 
		**5. Generic greetings** 
			- "Dear Customer"
			- Instead of addressing you by your name or your role, if an email addresses you with a generic greeting, that is another red flag.
			- It shows that this email was made to go to multiple people at once.

- But these are old rules and they hardly hold in the new age of AI, which operates on a different scale of social engineering altogether.
-  Today attackers use AI to write flawless, personalized messages, so good grammar is no longer proof that an email is safe.
### Checking a Link Before You Click
- The single most useful habit is checking where a link really goes without visiting it.
- On a desktop, **hover** your mouse over the link and read the true destination in the bottom corner of the browser.
- On a phone, press and hold (a **long-press**) to preview the same address in a popup.
- If the preview shows a domain that does not match the text you were promised, do not click.
- And if a request is unexpected, confirm it through a **second channel**: call a number you already trust rather than any contact detail inside the suspicious message.
- Let's step back. Notice the order we worked in. We read the sender before trusting the name, checked the domain for lookalikes, previewed the link before clicking, and treated urgency as a reason to slow down rather than speed up.
- That sequence, verify the source then verify the destination then verify the request, transfers to any suspicious message, in any inbox, on any device.

    **ANS** 
    `hover`
    `lookalike domain` 
    `second channel`


**NOTE** : 
	`One of those five checks would have caught the 2016 alert on its own. The sender address looked like Google's, the greeting used his first name, and the grammar was clean. The link was the tell: the button pointed at a shortened` bit.ly `address, and no genuine Google security alert sends you to a link shortener. When four signals look fine, the fifth still decides it. In the next task, you sit in McSkidy's chair and run all five against a live Wareville inbox, one email at a time.`

# The Verdict

- This is a hands-on section where you open the Wareville inbox using the View Site button and check the emails one by one.
- For every email, do the checks from Task 3 in order :
    1. Expand the sender and check the real email address, not just the display name.
    2. Hover over the link (long-press on mobile) to see where it actually goes.
    3. Check the greeting, the urgency and the offer.
    4. Decide whether it's real or phishing.
- After you answer, the inbox shows you the red flags in that email and explains why it was real or fake.
- Not every scary email is a scam. A real email can also be urgent and have a scary subject line, and a fake one can have perfect grammar.
- A lookalike domain or a mismatched link gives away most scams. Some phishing even comes from a real address because the sender's mailbox was hacked first, so always confirm unexpected requests through a second channel.
- Clear the pass score and you get the flag on screen.
- Verify the source, then the destination (link), then the request.
- If anything fails, don't click. Report it and confirm through a channel you already trust.

    **ANS** 
    `THM{wareville_mcskidy_last_line_of_defense}`