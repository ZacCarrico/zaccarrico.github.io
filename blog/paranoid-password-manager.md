I've been reluctant to use a password manager because if anyone gains access, they have the passwords to everything. This is true. But I didn't understand that with enough barriers, it becomes extremely unlikely. This post is for people who are also suspicious of password managers and want to use them safely.

First, here is a bad configuration. If a single password gives access to all your passwords, that is bad. This is how I thought password managers worked, and a poorly set up one does work this way.

The best practical configuration is this:

1. Only your approved devices (for example, your phone and laptop) can access the password manager.
1. You are automatically logged out of your devices when you're not using them.
1. Your master password and device passwords are different, and each is strong.
1. You are automatically logged out of your vault. "Vault" is a Bitwarden term. It means you are still logged into Bitwarden, but your vault is locked. 1Password works the same way. Every login then requires you to unlock the vault. This stops someone who gets into your laptop, with your browser open, from also getting into all your accounts.
1. You use fingerprints to unlock your device and your vault.

Here are the questions I needed answered before I was ready to start.

## Why not remember my important passwords and reuse one password for accounts I don't care about?

1. It's unrealistic to remember many unique, strong passwords.
1. If the passwords are only in your head, you have to type them in. A fingerprint can fill them in for you instead. Typing exposes your passwords to keyloggers and phishing sites.
1. You may start caring about accounts you thought you wouldn't.

## Why not use Google's password manager (or Apple's, though I don't know how it works)?

Everyone leaves Chrome open. Once someone gets into your device, they are also logged into all your accounts.

## What if I don't have the device with my password manager on it?

This covers the case where you've lost all your devices or are too far away to reach them.

1. Create a separate password manager account that stores your recovery codes. You can't restrict this one to specific devices, because the point is to reach it from a new device with only its password. This is a risk. But an attacker would need to know this account is linked to your primary one. They would also need the master password for both. Don't use the same master password for both. The risk is low.
1. On a new device, log into the recovery account and get the recovery code. Then log into your primary password manager with the recovery code and your primary master password.

I hope this helps you set up your password manager.
