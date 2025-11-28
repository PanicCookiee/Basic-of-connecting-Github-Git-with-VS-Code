# Git-Github-VS code Journey

# Start
Make sure you have powershell installed
Install git :

--------------------------------
## Setup:
If you are using Git with Powershell + Windows ssh-agent: 

Use: External OpenSSH
already configured:
Set-Service ssh-agent
Start-Service ssh-agent
Windows' built-in OpenSSH in C:/Windows/System32/OpenSSH/ssh.exe

Next:

Choose: Open SSL Libary
Because Github uses HTTPS with TLS, and Git for Windows has historically been designed around OpenSSL if i am not mistaken

Next:

Choose: Checkout Windows-style, commit Unix-style line endings
Github, Linux, macOS, and servers all use LF (Unix) line endings. Windows uses CRLF line endings.

Next: CHoose Use MinTTY (the default terminal of MSYS2)
it is hte default Git Bash terminal

Next:

Choose Fast-foward or merge (DEFAULT - Recommended)
safest and most beginner friendly

Next: 

Choose: Git Credential Manager
Even though you're using SSH for Github, GCM still gives you secure storage of Github credentials if you ever use HTTPS.

Next:

Choose: Enable file system caching.
makes Git operations much faster on Windows.

--------------------------------

# How to connect VS-Code with git/github
Run these commands in the Admin PowerShell:
Set-Service ssh-agent -StartupType Automatic
Start-Service ssh-agent
Get-Service ssh-agent

Set-Service → makes ssh-agent start automatically with Windows.

Start-Service → starts it right now.

Get-Service → lets you confirm the status is Running.

Once this is done, you can close the admin window.

3. Generate an SSH key pair (normal PowerShell)

Now open a normal PowerShell window (no admin needed).

3.1. Check if you already have keys
ls ~/.ssh


If you see things like id_ed25519 or id_rsa, you already have keys.
If not, create a new one:

3.2. Create a new SSH key

Use your GitHub email in the command:

ssh-keygen -t ed25519 -C "your_email@example.com"


You’ll see:

“Enter file in which to save the key”
Press Enter to accept default:
C:\Users\<YourUser>\.ssh\id_ed25519

“Enter passphrase” (optional but recommended)

Type a passphrase → more secure

Or just press Enter twice for no passphrase

This creates:

Private key: ~/.ssh/id_ed25519

Public key: ~/.ssh/id_ed25519.pub

The private key stays on your machine. Do NOT share it.
The public key is the one you’ll paste into GitHub.

4. Add your private key to ssh-agent

Still in normal PowerShell:

ssh-add ~/.ssh/id_ed25519


If you used a different name, use that path instead.

To confirm it’s loaded:

ssh-add -l


You should see a fingerprint line for your key.

5. Copy your public key to the clipboard

This is what you’re going to paste into GitHub:

Get-Content ~/.ssh/id_ed25519.pub | clip.exe


Now your public key is in your clipboard.

6. Add the key to your GitHub account

Go to github.com and log in.

Top-right: click your profile picture → Settings.

In the left sidebar, click SSH and GPG keys.

Click New SSH key (or New key).

Title: something like XPS-13 or Home PC.

Key type: Authentication Key (default).

In the Key box, paste what you copied from PowerShell.

Click Add SSH key.

Now GitHub knows that this public key belongs to your account.

🔹 This step links your PC ↔ GitHub account, not just one repo.
Any repo using SSH under your account can now use this key.

7. Make sure Git uses the Windows OpenSSH client

Most modern Git for Windows versions use Windows OpenSSH automatically, but you can force it:

git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"


You only need to run this once.

8. Use SSH with a specific GitHub repository
8.1. Get the SSH URL from GitHub

On your repo page on GitHub:

Click the green Code button.

Switch to the SSH tab.

Copy the SSH URL, which looks like:

git@github.com:YourUsername/YourRepo.git

8.2. If you are cloning a new repo

In PowerShell:

git clone git@github.com:YourUsername/YourRepo.git


That repo will now use SSH by default.

8.3. If you already have the repo cloned with HTTPS

Go into the repo folder:

cd path\to\your\repo


Check current remote:

git remote -v


If it shows https://github.com/..., change it:

git remote set-url origin git@github.com:YourUsername/YourRepo.git


Now Git operations like git pull, git push will go over SSH.

9. Test that SSH to GitHub works

Run this from anywhere in PowerShell:

ssh -T git@github.com


First time, you’ll see something like:
Are you sure you want to continue connecting (yes/no/[fingerprint])?
Type: yes and press Enter.

If everything is correct, GitHub will say something like:

Hi YourUsername! You've successfully authenticated, but GitHub does not provide shell access.

That means SSH is working correctly.

10. Where / how to “access” your key later

On your PC:

Keys live in: C:\Users\<YourUser>\.ssh\

Public key file: id_ed25519.pub

Private key file: id_ed25519

On GitHub:

Go to Settings → SSH and GPG keys

You’ll see each key listed by its title

You can delete keys or add more (e.g., another computer)

Remember:

The private key never leaves your PC.

The public key connects your PC identity to your GitHub account.

The repo just uses an SSH URL; the key itself is not in the repo.

## If you wanted to clone the rep in a specific place

Just run cmd prompt/powershell

<cd ../../(for example Workspace)>

<git clone "rep link (SSH from github)">

Then from then on. cd ../../Workspace
cd (Starting letter of the rep and press tab and enter once the name shows up)

enter: code .
<this will open VS Code>


## git pull, git push, etc.

### <1. After Making changes>

<git status:>
shows the status of a change that CAN BE committed but has not yet. This tells you what has been changed but isn't currently tracked.

### <2. To add changes>
<git add . >
the " . " is to track ALL the changes.
if you did:
<git add README.md >
then it would only add that, and you'd do that with each file you would want to add.

### <3. Check changes (not applied)>
<git status:>
Shows what you added to commit but hasn't been committed yet.

### <4. Committing a change in code/github (applying)>
<git commit -m "(a message to tell what change you made to keep track)">
the -m on the git commit -m is a message thread that will be added and you will generally write the changes you made on it. As detailed as you want to be.

Example:
[
    git commit -m "Edited the README.md, to add instructions on how to connect github with VS Code/your computer/specified drive and how to make changes and commit them."
]

### <5. First time>
If doing this first time you will need to run:

<git config --global user.email "your@email.com">
<git config --global user.name "name you want to give">

Then

<git commit -m "(a message to tell what change you made to keep track)">

### <6. Now push into the REPO in github>
The change has not been made yet but to apply it and push it into GITHUB REP so you can see it.
Do:

<git push>

To push the code you committed.

### <7. Check your Github>

Should be there now!

## README.md

Are descriptions of your projects. Generally detailed
Do what you will, but formatted nicely with what you done would be better.

This is the description of our project.
This does not have to be exactly what I'm typing
At some point.. 

# Heading 1 #
## Heading 2 ##
### Big Bold ###