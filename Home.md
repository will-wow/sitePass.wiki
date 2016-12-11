# sitePass: a unique password generator

Like most folks on the internet these days, I have more logins than I can possibly remember. Usually, that means people are going to use the same password for a bunch of different sites. The problem, of course, is that if one site's database of passwords is compromised, you're vulnerable. You can use a password management tool, but then you have to either keep it with you on a flash drive or trust one site with all of your passwords (and lose access when you don't have an internet connection).

sitePass is another solution. It works best as a Chrome extension that lives in your browser, though you can also use the web version. You give it the url of a site (say, google.com), a password (say, password). It combines them using a one-way SHA-256 hash, then uses the encrypted output of that to generate a secure, unique password. Give it a different site (or a different iteration number, if you need to reset a password periodically) and the same base password, and you get an entirely different secure password. This allows you to remember only one password, but give unique and hard-to-break ones to all of your sites. Or you could use multiple passwords, and use sitePass to make them more secure. It only uses Javascript on your machine, so your base password never leaves your computer, keeping you safe and secure!

You can use the web version anywhere (including your smartphone or tablet), install the extension (which pulls the url from your current tab) for your personal computers, or install the Android app for offline use.

- [Android App](https://play.google.com/store/apps/details?id=net.whentheresawill.sitepass)
- [Check the sitePass source code on GitHub](https://github.com/whenther/sitePass)
- [Chrome Extension](https://chrome.google.com/webstore/detail/sitepass/knipommgdbefafccijppfjoiokhcedgn)
- [Web Version](http://whenther.github.io/sitePass)

## The Problem
When choosing a good password, you want it to be two things: strong, and unique. Let's talk for a second about what that means, and then why sitePass can help.

A strong password is one that is hard for a person or computer to guess. Since any half-way decent software is going to have some kind of limit of password attempts before it locks you out, the real danger to passwords is called cracking, which happens when attackers get access to a website's list of usernames and encrypted passwords. Most sites keep hashed passwords, which are long strings of characters that can be generated from a password, but can't be translated back. When you type in your password, the site hashes it, compares the result to its recorded hash, and lets you in if they match. That way, the site can check if you have the right password without actually storing the real thing.
 
But sometimes attackers are able to get their hands of these tables, and they use scripts that can rapidly hash millions of passwords, or check against a pre-hashed table, to find one that matches your hashed password. Once they find a match, they have your password, and can log in as you anywhere you used that password with the same username. However a sufficiently hard-to-guess password will resist this kind of attack.

These cracking scripts don't simply try every combination of characters in order. Instead, they focus on common passwords, dictionary words, visual substitutions (E to 3 for example) and numbers like birthdates. (For a more through explanation of cracking, check out the excellent Ars Technica article about it. So, randomized passwords like the ones sitePass creates are much harder to guess. However it's next to impossible to memorize even one, let alone one for each login.
 
That brings us to the second requirement: a unique password that you haven't used elsewhere. If an attacker cracks your password (or gets it in a phishing scam) for a forum, for instance, you might not be that worried if you don't use that account much anyway. But their next stop will be to try that same password and username at Gmail, Facebook, banking sites, and other places that you REALLY don't want someone getting in to.

sitePass aside, there is a middle ground between strength and memorability. Security experts recommend using a passphrase, which is a hard-to-guess sentence that includes some numbers. You take the first letter of each word and every number, and use that as your password. It's fairly easy to remember, and almost as secure as a randomly generated password. It's still hard to remember a bunch of them - but a passphrase would make a good candidate for a sitePass seed password.

## The Solution
So, passwords should be strong and unique, but then nobody can remember them. That’s a problem!

Password managers solve it by randomly generating secure passwords and remembering them for you. The user then either logs in to the password generator’s site or brings up its software, enters their master password, and gets the password for a particular account. This solution is much better than trying to remember good passwords (or writing them down on a card in your wallet), but comes with its own problems. The first is security – one site or file has all your secure passwords. If it’s compromised, so are you.
 
The second problem is accessibility. If you keep your passwords on a webserver, you need internet access to get to them. If you keep them in a file, you need that file with you. Keeping it on a flash drive could solve that, but plugging in your flash drive every time you want to log onto Facebook is a big nuisance. And what if you lose it?

sitePass takes a different approach. Your passwords are generated every time you need them, so they don’t need to be stored anywhere. All you need is your base password, which is only stored in your head – and everyone can remember one good password. The Chrome extension works offline, and the web version works great on smartphones, so you’ll never be without your generator, which means you’ll never be without all your passwords.

![SHA diagram](https://github.com/whenther/sitePass/raw/master/SHA-256_v2.png)

When it comes to those two important points, security and uniqueness, sitePass has you covered. First, it takes your url, iteration number, and password, and uses the SHA-256 hashing algorithm to generate a unique, one-way hash. Then, it uses the hash as the seed for an ARC5 random number generator, which creates a password with at least two lowercase letters, two uppercase letters, one number, and one symbol, which is 10-14 characters long. Finally, it shuffles those characters with a Fisher–Yates shuffle. The smallest change to any of the inputs gives you a totally different password, and the magic of SHA-265 means it’s impossible to get your original password from the output.

That means that if an attacker steals a hash of your password from a site, they probably won’t be able to crack it. If they do, or if they get it in a phishing attack, they won't be able to use it on any of your other sites. And once you realize one of your accounts has been compromised, just bump the increment number up by one for that site to get a totally new password, and you’re safe again!

## Vulnerabilities
I think sitePass is really cool. And yes, I do use it for some of my accounts. That some is important, and I’ll get back to it later. But the important thing is that, while I think it’s a useful tool, I AM NOT A SECURITY EXPERT. I tried to think of every eventuality, but it is definitely possible that there is some vulnerability that I missed. My advice would be to use sitePass – but maybe just come up with your own passwords for critical accounts, like banks.

But even assuming there aren’t any big holes, sitePass still isn’t a magic security wand.
 
While sitePass keeps your passwords unique, you still aren’t immune to having individual accounts compromised. That’s a lot better than having a lot of accounts compromised, but it’s not perfect.

Any password, no matter how strong, is vulnerable to phishing attacks, so it’s important to make sure you trust the site you’re typing your login info into. Also, modern computers can crack better and better passwords, and the truth is that most passwords will eventually be cracked, given enough time. A sitePass password will take longer than most to crack, which gives you enough time to change it if you know one of your sites has been compromised. But you have to actually do that. So if you think you’ve been a victim of a phishing or cracking, make sure to increment your sitePass password for that site to keep yourself secure.

Also, sitePass works best when an attacker doesn’t know you’re using it. If they have your hashed password, and don’t know it was generated with sitePass, they’ll be trying to crack a very secure password, which is hard. But, the algorithm behind sitePass is public (in fact, it’s open source). So if for some reason they guessed you were using sitePass, they could simply take every password guess, run it through the sitePass algorithm, and then try hashing it. Granted, somebody would have to take the time to write that script, which would only happen if a lot of people started using this tool, which right now is definitely not the case. And, even if that happened, sitePass would continue to be another level of security. After all, attackers would have to try each password with sitePass, and then without it, which doubles their cracking time.

The unfortunate truth is that security is always a moving target – as soon as someone comes up with a new defense, attackers start working on overcoming it. But, I think sitePass can be a useful part of your defensive arsenal.