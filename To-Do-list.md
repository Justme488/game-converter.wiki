* Currently I have the progress bar set to --pulsate (it just moves back and forth until the process finshes)
I would like to make the progress bar actually work, so if anyone has any ideas, please let me know.

* The batch conversion is a loop that's in a sub shell. This is so the cancel button on progress bar can stop the conversion. The problem is, the progress bar pops up a new window for every file in the loop, and takes focus. This makes it very difficult to do anything on the pc while converting.