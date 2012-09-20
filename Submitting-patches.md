### Submitting patches via git

The corosync project uses git for version control and it is helpful for submitted patches to follow the git work flow to optimize the opportunity for review and merge.

#### Setup git

install git and git-email via your distribution tools. In RPM distributions, this can be done via

    [sdake@beast sdake]# yum install git
    [sdake@beast sdake]# yum install git-email


Add the following to your ~/.gitconfig so that commits appear to come from you and are signed with your name and email address.

    [user]
        name = yourname
        email = yourlogin@youremail

For example, sdake's looks like

    [user]
        name = Steven Dake
        email = sdake@redhat.com

#### Setup repository

    [sdake@beast sdake]$ git clone git://github.com/corosync/corosync.git

#### Make your suggested changes

    [sdake@beast sdake]$ cd corosync

Make changes to the repository which represent the bug or feature you want to add.

    [sdake@beast sdake]$ git commit -s -a

After the editor opens with the list of changed files, enter a commit log.

The commit log should follow this format:

Enter a one line description of the change

<enter>

Enter a multiple line description of the patch and rationale

Save the results, and send the commit to the mailing list:

    [sdake@beast sdake]$ git send-email --to=discuss@corosync.org --smtp-server=YOURSMTPSERVERHERE -1

This will send the patch to the list and format it properly for merging into the tree
#### If changes are requested to patch

Please don't take personal offense if changes are asked in a patch. We have many users and we don't want to break the tree with changes.

Make suggested changes in the repository

    [sdake@beast sdake]$ git commit -s -a --amend

Add amended description to commit log

    [sdake@beast sdake]$ git send-email --to=discuss@corosync.org --smtp-server=YOURSMTPSERVERHERE -1
