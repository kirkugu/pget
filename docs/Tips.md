# TIPS for using pget

1. Think vim!
2. Searching Made Easy
3. Formatting Entries
4. Reduce Passphrase Prompts
5. Security Tip: Clear Cached Master Passphrases

---

### 1. Think vim!
Initially pget was vim based only. As the UI was developed
vim like keystrokes were used to quickly launch what is
needed most and quickly using just the right hand:
| Key | Action |
|-----|--------|
| j | Up |
| k | Down |
| h | Hide and unhide secrets/password | 
| l | Look/show more information on an entry |
| y | Yank to the clipboard |
| / | Slash to search |
| ? | Help Page |

---

### 2. Searching Made Easy

Command Line: Search the default vault for all entries with the pattern "bank":
```
$ pget bank
```
Command Line: Search the specific vault "Work" for the pattern "microsoft"
```
$ pget -v Work microsoft
```

User Interface: Use slash "/" by itself to the first 40 entries

User Interface: Use slash + Space "/ " to view ALL entries in the vault.

<img src="../gallery/04-PGET-View_ALL_Entries.jpg" width=70%>

---

### 3. Formating
The format of a vault file is 4 fields separated by tabs:
```
Title [tab] ID [tab] SECRET [tab] Comment
```

Here are some formatting tips to make searching easier:

**Multiple ID's and Comments**: Use verticle bars "|" as a separator for multiple ID's and Comments:

<img src="../gallery/08-PGET-Add_Entry_Multiple_IDs_Comments.jpg" width=70%>

**Categories:** Use Categories before the title to group searches together<br>
&nbsp;&nbsp;&nbsp;&nbsp;**Category: Title** <p>

&nbsp;&nbsp;&nbsp;&nbsp;Shop: Amazon <br>
&nbsp;&nbsp;&nbsp;&nbsp;Shop: Best Buy<br>
&nbsp;&nbsp;&nbsp;&nbsp;Shop: Costco <br>

<img src="../gallery/09-PGET-Categories.jpg" width=70%>

---

### 4. Reduce Passphrase Prompts

If you frequently launch pget or perform multiple searches throughout the day, you can increase the GPG agent cache duration to reduce how often you need to enter your master passphrase.

For example, you can configure GPG to cache your master passphrase for 15 minutes of inactivity, with a maximum cache duration of 60 minutes.

**See the document:** Customize.md, Section #9 - GPG Master Passphrase Caching.

---

### 5. Security Tip: Clear Cached Master Passphrases

When you are finished using pget or stepping away from your computer, you can manually clear the cached master passphrases for all vaults by running:
```
$ pget -x
```

Alternatively, **press x** from within the pget interactive interface to clear the cache and exit. 

Clearing the cache forces GPG to request the master passphrase the next time you access an encrypted vault.

Keep your GPG agent cache duration as short as practical. Longer cache durations increase convenience but also increase the window of potential exposure.

---

