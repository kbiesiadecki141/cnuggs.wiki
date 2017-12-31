# cnuggs 
Welcome to the cnuggs wiki! Here, we will document our progress with chickennuggs.com. 

***
## Getting Started
This is for all of you GitHub noobs (**cough** Karen **cough** love ya boi) out there, even though I myself am a GitHub noob by most people's standards. Also, if for some reason you are not a GitHub noob and are reading this anyway, here's a **disclaimer** for you: there are bound to be several opportunities for you to say, "Well, technically..." in this wiki. This is because I am a college freshman; ergo, I am still developing (coding pun unintended). So don't judge me. Thanks. 

### Step 0: For super noobs
1. Make a GitHub account.
2. Open up a terminal window.
3. Install git if you haven't already. I think with Macs, you can type in 
> `yourname$ git`

and your computer will say something to the effect of
> `yourname$ giiirlll you need to install developer tools`

and then it'll do it for you. When it prompts you to install Xcode, reject it (unless you want Xcode for your own ventures). If you're using Windows, you're on your own. (Don't worry though; it's really not complex at all.)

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
- Making the branch
> `yourname$ git branch name-of-branch`
- Switching into the branch
> `yourname$ git checkout name-of-branch`

This way, you avoid accidentally breaking the master branch. _Note: whenever you checkout into a new branch, all of your uncommitted changes come with you._

2. Let's say you feel like you're done with your nugget-locator, and you want me to publish those changes on chickennuggs.com. You can now merge nugget-locator with your master, push your changes, and submit a pull request. I will review your changes and decide whether or not to merge yours with mine. (My master branch is what is shown when you go to chickennuggs.com.)

This got like, way longer than intended, especially considering I will probably be the only person who will ever get down this far. But if you did make it, congrats. Glad you joined the git-club and I hope we can collaboratively make a cool website! (Read: even though this website is a joke not to be taken seriously, I actually want this to be a cool side project. Which is why I'm being so extra rn.)




