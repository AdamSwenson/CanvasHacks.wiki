I think I figured out how to share my tool for helping me grade credit/no-credit assignments.

If you want to give it a shot, go here:

https://nbviewer.jupyter.org/github/AdamSwenson/CanvasHacks/blob/master/Notebooks/Credit%20only%20assignment%20tools.ipynb?flush_cache=true

That will grab a copy of the the notebook (think interactive webpage) I've set up for this. However, it won't yet be interactive. To use it, click the icon with three rings in the upper right corner which says 'Execute on Binder'. This will create a mini server for you to run the notebook; once you close the tab, the server will be purged and no data will be left.*

Once the binder instance starts up, click the button which says 'Run' a few times (each click executes the current field then moves to the next one) until you get down to 'Figure out what needs grading'. Some input fields should appear. That's where you put in the information the program needs to interact with canvas. I've added a few instructions for what to put in them.

Once you've input the token, class ids, and url, hit the run button to run the code under 'Figure out....' if all went well, you should see the names of the assignments which haven't been graded yet. If you don't want to upload anything, stop before the last 2 fields (under 'Upload the grades...'; even if you do run those, nothing will happen until you click the upload button which appears).

Hopefully this makes some sense. If you give it a shot, please let me know how it goes. If you'd rather try it with me there to walk you through it, I'm happy to help. And of course, if you're not interested at all, no worries!


* There is one potential problematic situation to be aware of: Once the binder instance opens up, if you share the binder url (not the nbviewer url above), it's possible that someone else could see the output (since they'd be looking at your private server). Closing your browser will destroy the server. The nbviewer url above doesn't have this problem because the notebook is not being run; so multiple people running their own binder instances won't be able to see what the others are doing. 