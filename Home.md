# ST2 implementation of TSEpro

## Emulation of TSEpro navigation in ST2

Most of modern text editors do navigation until the last char of a line. When you try to move right, it moves pointer to the next line. TSEpro, however, keeps on moving right, by means of adding spaces. If you do not enter any non-space char, this spaces will disappear when you move out of the line, so, just served for navigation purposes.

I've named all my TextCommand with the "daf" prefix (that's me) in order to avoid or minimize name conflicts with other users text commands.

So, I have here:
* **DafMoveLeftCommand**
* **DafMoveRightCommand**
* **DafMoveUpCommand**
* **DafMoveDownCommand**

They do the same as left, right, up and down commands, but in the TSEpro way.

## Copy chars above

I am very used to copy contents that are visible in the line just above the editing line in buffer. TSEpro has a nice command named **CopyCharAbove()**. I wrote an enhanced TSEpro macro (with the SAL language). It copies char by char, even if the previous line is empty, looking for the first non empty line above.

I have here:
* **DafCopyCharAboveSimpleCommand**. 1st version of DafCopyCharAboveCommand
* **DafCopyWordAboveSimpleCommand**. You are standing at a point. Use it for copying the word above
* **DafCopyCharAboveCommand**. You are standing at a point. Use it for copying the char above. It moves right for forward copying.

It's now June 1st, 2015. I've just started this project. I'll keep on updating it the next months.