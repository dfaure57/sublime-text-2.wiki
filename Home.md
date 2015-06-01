# Emulation of TSEpro navigation in ST2

Most of modern text editors do navigation until the last char of a line. When you try to move right, it moves pointer to the next line. TSEpro, however, keeps on moving right, by means of adding spaces. If you do not enter any non-space char, this spaces will disappear, just served for navigation purposes.

I've named all my TextCommand with the "daf" prefix (that's me) in order to avoid name conflicts with other users text commands.

So, I have here:
* DafMoveLeftCommand
* DafMoveRightCommand
* DafMoveUpCommand
* DafMoveDownCommand

They do the same as left, right, up and down commands, but in the TSEpro way.