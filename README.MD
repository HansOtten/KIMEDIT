## KIMEDIT - full screen text editor for the KIM-1, VT100, 80 x 24

A general module: start it from the KIM monitor, or call it as
a subroutine from another program.

# Start from the monitor (TTY mode)

```
 EDORG+0   new text
 EDORG+3   edit the text that is in the text area
Subroutine
 EDORG+6   JSR with A = 0: new text, A = 1: text in the area.
           Returns after ^Q, TXTEN is the address of the end.
           Page zero used by the editor is saved and restored.

The text: ASCII, each line ends with CR ($0D), after the last
character there is a $00. It starts at TXTB. While editing the
text has a gap at the cursor, after ^Q it is in one piece.

Keys (change them in KEYTAB)
 arrows  ^E ^X ^S ^D   up, down, left, right
 Home End      ^A ^Z   begin, end of line
 PgUp PgDn     ^U ^P   page up, down
 Ctrl-Home Ctrl-End ^T ^Y   begin, end of the text
 Backspace     ^H      delete before the cursor
 Del                   delete under the cursor
 Ins           ^J      insert or overwrite, INS or OVR is on the
                       last row. Return, Tab and paste always insert
 Tab                   spaces up to the next multiple of 8
 ^B            mark: start selecting with the cursor keys, again:
               stop. Shift with a cursor key also selects
 ^C ^K ^V      copy, cut, paste
 ^F ^G ^R      find, find next, replace
 ^N            new text
 ^W ^O         save (write) to memory, load (open) from memory
 ^L            go to a line, asks for the number. Only Return: draw
               the screen
 ^Q            quit
The cursor keys may send VT100 codes (ESC [ A) or the WordStar
codes ^E ^X ^S ^D, like the console of the KIM-1 Simulator.
Lines can be 240 characters, the screen moves sideways.
In a question Return is ready, ^C stops.
```

Build: ptasm -65 -b kimedit.asm kimedit.bin  
Or include it in another program. That defines EDSETS and gives the five addresses below itself, as in KIM5EDIT.ASM.