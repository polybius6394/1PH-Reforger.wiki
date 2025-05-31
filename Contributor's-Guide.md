# Ground Rules
Hey, if you're here, you're probably looking at helping us make mods. We're happy to have you, and happy to help, but we have a few ground rules that should be laid out first.

**1. Don't delete or overwrite others' work without permission.** We're here to work with each other, not against each other.

**2. Respect mod licenses.** In general, give credit, and keep stuff within 1PH if you don't have permission to do otherwise!

**3. Try to keep your contributions as bug-free as possible.** You are responsible for your work - don't break stuff!

**4. When adding dependencies, check with 1PH's admins first.** We've got a whole thing for that - "oh shiny!" is bad.

**5. Have fun.** We're all here voluntarily - if you don't want to work on something, don't work on it. It's as simple as that.

That being said, let's get you set up.

# Setup

So, this guide will assume that you are new to GitHub (most of us are tbh).

If you haven't already, register a GitHub account, and contact the repository owner (poly) for contributor status. It may take a while to get the status, but you won't need that until the time comes to upload.

While it is possible to directly contribute from a browser, it's *highly* recommended to use GitHub Desktop. Beyond that, and Reforger Tools, you won't need any other applications.

### GitHub Desktop Installation

To install GitHub Desktop, download the installer at https://desktop.github.com/download/.

Once installed, open file explorer and navigate to the installer, and double click it to run.

Sign into your GitHub account, and then head back to the main (code) page of this repository.

### Cloning the repository

On the main (code) page of this repository, click the green "<> Code" button, and then "Open with GitHub desktop".

You should see the "Clone a repository" menu in Desktop now. Don't touch any of the options yet, this next part is important.

### Picking a file location

There are three things you can do here;

**1. Directly link GitHub Desktop to Arma Reforger Tools.** To do this, you can set the local path to "C:\Users\\[user]\Documents\My Games\ArmaReforgerWorkbench\addons". If you do it this way, any time you sync your local files with the repository's, you are directly modifying or uploading the files available in Tools, and vice versa.

**2. Link GitHub Desktop to Arma Reforger Tools though a Symbolic Link.** This is advanced computer nerd shit, so I won't go into detail, but essentially, you can make your computer think that one folder is in a different folder. This is really good for if you want to, for example, store the project files on an external drive to save space, while keeping it directly linked.

**3. Use separate folders for the repository's files and your local files.** This is slower and more space-consuming, but ensures that you don't accidentally overwrite files (or have files overwritten) when syncing. You'll need to manually copy files between the folders when pushing or receiving updates.

Any of these methods work, and it's up to your personal preference which one you use. If you're unsure, I recommend using the third option, to avoid possible unintentional overwrites/deletions. Remember: we can roll back changes through GitHub if something goes wrong.

### Setting up Reforger Tools

Assuming you own Arma Reforger legally, you should also have access to Arma Reforger Tools on Steam.

Search for "Arma Reforger Tools" in your Steam Library, and adjust filters if necessary. Install it like you would install any other game.

Once installed, launch it, and you should see a "Projects" menu pop up. By default, this should show anything within "C:\Users\\[user]\Documents\My Games\ArmaReforgerWorkbench\addons".

If none show up, click the "Add Project" dropdown, and then select "Scan for Projects". Navigate to "C:\Users\\[user]\Documents\My Games\ArmaReforgerWorkbench\addons", and then click "Select Folder". This should add all mods from the repository into Tools.

Click the "Add Project" dropdown, and then select "Scan for Projects". Navigate to "C:\Users\\[user]\Documents\My Games\ArmaReforger\addons", and then click "Select Folder". This will make every mod you have installed readable (not editable) in Reforger Tools, allowing you to use them as dependencies. Note that you'll need to do this again to update the available mod list, e.g. after installing a new mod.

Once all of that is done, you should have a full list of all of the repository's mods, and all mods you have installed for Reforger.

To open a project, double click on any project (or right click and select "open").

unfinished. to write: contributor, syncing/publishing (and considerations), version numbering