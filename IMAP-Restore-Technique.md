## Problem Description
So muscle memory kicked in and after pressing alt -A (select all) I pressed shift-delete (delete - no Trash)

Farrrk about 4000 emails gone...

Ok not so bad I have a very recent backup of my emails held in a copied profile folder! (just lucky this time)

I created a new profile and imported my backup up files into the new profile. So far so good there are all my emails.

However my emails are still deleted on the imap server! If I allow the new profile with the imported emails to connect to the server it simply deletes them all again...

So my question is how do I restore my emails from my new profile up to the imap server and maintain all the information such as the read and reply flags etc..

I have tried dragging and dropping from the new profile to the original profile but you cannot seem to do that

I have tried copy the whole inbox file to the original profile. but again it just gets deleted. There are no emails in the original profile so that might be why its deleted?

## Idea
Try moving the imported emails into a local folder before you connect to the server. That will probably stop the sync from deleting them.

## Solution
### In theory
I'd try the following (just been through a massive ball-ache of transferring IMAP servers):

backup that backup profile

create a new account in TB with the "Local Directory" in the "Server Settings" of "Account Settings" pointing to the spare profile

use fake server / credentials so no sync can happen

copy messages from new, fake account to main account

hope to hell TB doesn't just stop part way through copying

hope also that TB is still copying when the status bar stops updating

eventually, all messages can be copied over...

spot check folders side-by-side between accounts for corrupted mailboxes

Ought to work...

### Completed steps
You are correct in the best way to deal with this.

This is what I did in the end.

I created a new profile with only the one email account, the one I was having issues with and shutdown TB.

I went into the profile and created a new folder Mail\Local Folders\mail.domian.sbd This then is a subdirectory of the local folders

I then copied the account folders from the original IMAPMail folder in the backup

When I restarted TB it successfully found those folders and indexed them as local folders. I went back online so that I could copy the emails across individually.

I then went through the local folder inbox and deleted all extraneous emails and errors. For some reason Thunderbird does not correctly index mail in a copied mbox file and will see any "From " word as the delimiter to start a new email if it is the first word on a line. The telltale signs of this are a blank subject and the word after the "From " becoming the sender so "From the" uses "the" as the sender.

After deleting all those broken emails (all were unwanted anyway) I removed all spam and other emails which seemed to reappear as well

I was then able to copy the emails to the imap inbox and have them succesfully restored.

## Reference
Ref: https://www.reddit.com/r/Thunderbird/comments/1759gif/ok_i_know_i_am_stupid_i_accidentally_deleted_all/