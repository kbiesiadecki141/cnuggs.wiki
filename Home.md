# cnuggs 
Welcome to the cnuggs wiki! Here, we will document our progress with chickennuggs.com. 

***
## Getting Started
This is for all of you GitHub noobs (**cough** Karen **cough** love ya boi) out there, even though I myself am a GitHub noob by most people's standards. Also, if for some reason you are not a GitHub noob and are reading this anyway, here's a **disclaimer** for you: there are bound to be several opportunities for you to say, "Well, technically..." in this wiki. This is because I am a college ~freshman~ junior now haha; ergo, I am still developing (coding pun unintended). So don't judge me. Thanks. 

## Letter from the editor
You may be looking at this and thinking, "Wow. This is high effort. Also, reading is hard. Goodbye." Ok, fair; this document is only useful if you read it and try to understand. Yes, you can (and absolutely should!) Google/stack overflow a lot of stuff to answer your git questions and fix your mistakes. But I think sometimes it's nice to understand what you're doing, instead of blindly copying and pasting the most upvoted solution on Stack Overflow with no idea what just happened. We've all been there, and we're all probably going back sooner than we'd like. But I hope that this helps develop your understanding of how it all works so you can act with intention! Also I just think Git is pretty cool and it can make you feel like a wizard or a hacker and that's fun.

### Step 0: For super noobs
1. Make a GitHub account.
2. Open up a terminal window.
3. Install git if you haven't already. I think with Macs, you can type in 
> `yourname$ git`

and your computer will say something to the effect of
> `yourname$ giiirlll you need to install developer tools`

and then it'll do it for you. When it prompts you to install Xcode, reject it (unless you want Xcode for your own ventures). If you're using Windows or Linux, you should just download Git Bash. If you want to use Github Desktop, you're on your own... I'd recommend just going through the command line :-) Flex on your friends with your ba$h skillz.

Just to be thorough, considering this is for super noobs, please don't type in the `yourname$` part. 

4. Do whatever GitHub initial setup you're supposed to do; I don't remember the steps. Google it.

### The Rest of the Steps 
1. Go to www.github.com/kbiesiadecki141/cnuggs.
2. Click "Fork" at the top right. A weird animation of a fork should pop up and redirect you to _your_ fork of my repository.
3. Copy the link for your fork, which should be something like www.github.com/yourname/cnuggs.git. 
4. In the terminal, navigate to where you would like to keep your cnuggs directory. Then, type 
>`yourname$ git clone https://github.com/yourname/cnuggs.git`
5. Magically, all of the code for cnuggs should now exist in your computer, ready to be modified!

### Making Changes to cnuggs
0. If you have little to no experience with git, watch a few tutorials.
1. Before you start modifying code left and right, you should probably switch to a branch that isn't master (called a "topic branch"). The main idea is that the master branch should be clean: no bugs, no weird errors, etc. while topic branches are created temporarily when you are working on a specific aspect of the code. For example, if you were going to add a Google map element that locates all of the nearest McDonald's, you could call your branch "nugget-locator". 
- Making/switching into the branch
> `yourname$ git checkout -b name-of-branch`
- Switching into an existing branch
> `yourname$ git checkout name-of-branch`

This way, you avoid accidentally breaking the master branch. _Note: whenever you checkout into a new branch, all of your uncommitted changes come with you._

2. Let's say you feel like you're done with your nugget-locator, and you want me to publish those changes on chickennuggs.com. You can now merge nugget-locator with your master, push your changes, and submit a pull request.  I will review your changes and decide whether or not to merge yours with mine. (My master branch is what is shown when you go to chickennuggs.com.)

### Updating your local cnuggs
If you've gotten this far, presumably, you have a local copy of cnuggs on your machine. But what if someone made a change to our shared repo? How ever will you get this change on your computer??

- Fetching changes from remote 
> `yourname$ git fetch`
- Merging branches into your current branch (in general)
> `yourname$ git merge branch-name`
- Viewing your local/active branches
> `yourname$ git branch`
- Viewing all branches on your computer
> `yourname$ git checkout`
- Pulling changes from remote
> `yourname$ git pull origin master`
-- The "origin" refers to the name of the remote repository you are pulling from. Usually, it'll be origin or upstream, unless you explicitly add other remote repos (`git remote add name-of-repo https://github.com/repourl.git`). To see your remotes, type `git remote -v`. Origin is your remote; upstream is my remote (in this case).
-- The "master" specifies the remote branch you want to pull from.

You may be wondering: what's the difference between a fetch and a pull? A pull is actually a fetch followed by a merge. 

## No Good Very Bad Merge Conflicts
At some point in your gitastic adventures, you will encounter the disgusting realm of the Merge Conflict. Merge conflicts occur when you are trying to merge two versions of code that Git is unable to resolve on its own, usually if you've changed the same lines as the other person or if someone deleted a file when you didn't. 

Git's [\~*aesthetically\~*](https://www.merriam-webster.com/dictionary/sarcasm) pleasing solution for delineating your code from the other code looks a little something like this:

```
... la la la the perfectly mergeable part of your code...
<<<<<<< HEAD
HEREIN LIES THE CODE IN CONFLICT
THIS PART (BETWEEN THE >>> HEAD AND THE ====) WILL BE YOUR CODE (I THINK)
=======
THIS IS THE OTHER PERSON'S CODE
wHoSe coDe wILl wiN??
>>>>>>> other-persons-branch (note: sometimes this will be an ugly looking hash code)
... la la la the rest of your code
```

Yes, you will have to manually go into your code and delete the parts of code that conflict. It's as fun as it sounds. Necessarily, you will then have to verify that everything works as expected after resolving every single conflict. (Compile! Run! Unit test! Integration test! Ask Kat! Ask someone else!)

When you're done, type `git commit` and hit enter. You'll be taken to a vim editor (calm down) that will automatically populate a commit message describing your merge. You can edit it if you feel comfortable with editing in vim (ask Kat!) or just yeet outta there by hitting Esc and typing `:wq`. (But pretty much nobody edits the merge commit messages so don't bother unless you really need to get your mergey feelings out or something.) 

### Other Useful Git Commands
- Showing the commits on your current branch
> `yourname$ git log`
(to go up and down, use k and j keys or the space bar to go by pages. to quit, press q. a.k.a. learn vim)
- Status
> `yourname$ git status`
(stub: define tracking)

This got like, way longer than intended, especially considering I will probably be the only person who will ever get down this far. But if you did make it, congrats. Glad you joined the git-club and I hope we can collaboratively make a cool website! 
