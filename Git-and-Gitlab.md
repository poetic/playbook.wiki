# Git and Gitlab instructions

Git and Gitlab are tools we use to collaborate on projects, and keep track of changes to our code.

### TL;DR

* Poetic's Gitlab URL: http://git.poeticsystems.com
* Create projects under groups (it makes collaboration easier)
* [Write useful commit messages.](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)


## Git: Version Control Par Excellence
Git is a powerful version control system created by Linus Torvalds (more famously known for creating the Linux operating system). Complete documentation is available at:

* http://git-scm.com/

While incredibly powerful, git can also be confusing, especially if you’re new to version control. Here is a gentle introduction that will get you started:

* http://blog.teamtreehouse.com/git-for-designers-part-1

We’ll assume a basic understanding of git moving forward. As with any skill, it takes practice to to gain confidence with a new tool. Since git is very popular, Google is always a good resource. Feel free to add any useful links to the list above. Also, it’s becoming the standard VCS at Poetic, so you shouldn’t have any trouble finding someone more experienced to answer any questions you may have.

## Gitlab: Our very own private GitHub

No doubt, you’re already at least passingly familiar with GitHub. It’s a great place to find and share code with other open source developers and projects. They operate on a basic freemium business model. Publicly accessible code repositories are free, but it costs to have private repos.

Since most complex Drupal sites usually require one or more custom modules, and always have a theme specifically designed for the client, we need to have lots of private repos. Add to this any number of other projects requiring private source control, and the costs start to add up pretty quickly.

This is where Gitlab (https://about.gitlab.com/) comes in. Gitlab is essentially an open-source clone of GitHub. With it, we can host an unlimited number of private repos. The only limitation to its capacity appears to be the hardware we host it on, so it should scale to suit our needs indefinitely.

The URL of our Gitlab instance is: http://git.poeticsystems.com/

## Your Gitlab account

To get started with Gitlab, you’ll need an account. Currently, this requires an administrator to create one for you. In the future, we’ll be looking at using LDAP for a single sign-on solution across most of our tools. But for now, contact a leader to have an account created for you, if you don’t have one already.

When an account is created for you, you’ll receive an email with a temporary password and login instructions. Go ahead and click the provided link, and follow the instructions to change your password. Should you ever forget your password, an administrator can reset it for you.

Your Gitlab account allows you to create projects, that will each have a git repo associated with it. By default, these projects will be created under your account. This is fine for private projects, experimental code, and so forth. But generally, we’ll want to keep our projects in groups.

## Gitlab groups

Gitlab has a concept of ‘groups’ that allow users and repos to be… grouped. Basically, it’s just a good way to share, structure and organize projects. On the home page, you’ll find a block on the right listing your projects. The ‘groups’ tab at the top of this block will show you the groups that you belong to, along with a button to create a new group. If there isn’t already a group for the client or site that you’re working on, go ahead and create one now.

## Gitlab projects

Gitlab projects each have an associated git repository, issue queue, and wiki. When you are on a group’s page, you’ll find a list of projects on the right, along with a button to add a new project. If the component (module, theme, etc.) doesn’t already have an associated project, go ahead and create one now.

Give it a name and description, then follow the instructions on initializing the git repo, and pushing your initial commit. Once that’s done, refreshing the page will show you the project history, listing events (such as creating new branches, pushing code, etc.) specific to that project. These events are also listed at the groups level, for all projects under the group, and at the user level, for all projects and groups to which you’ve been assigned. This is a great way to see what’s happening within your projects.