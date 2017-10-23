# 10/22/17 - Some notes from last week:

**Great Progress!!**

Some observations/recommendations:

With the Hardware declarations all pulled out into a separate java program, it is no longer necessary to have the commands within TeleOp.  They can be replaced with calls to "robot."

All the code in Autonomous after init HW and before wait for start could be moved to the HW init method in the HW class.  That keeps the Autonomous code clean and ensures these commands get run regardless of which opmode is being run.

Also, the last code update was not saved to Git (the one with a commit comment of "IT MOVED" =D).  Missing:
* New timer setting for sensing
* new color ranges
* comment out of lift block
* restructure of while loop for hitting jewel

**Next stop:  Encoder Driving**

We currently have a time based drive for hitting the jewel.  Since this movement will affect all other movements, this first one needs to be consistent.  Maybe a 3" movement would do.?