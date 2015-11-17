```
modifiers: M1, M2, M3
additional keys: G1, G2, G3, G4, G5, G6

Windows behavior I am attempting to replicate:
- press M1 (lights up and remains lit)
- press G1: utilizes M1+G1 action

- press M2 (lights up and remains lit, M1 is no longer lit)
- press G1: utilizes M2+G1 action

The kernel driver someone wrote adds all the M# and G# keys are individual keys
so all the events come through when pressed, but G1 is just G1 and is never modified
by the last pressed M# key.

So should the driver be modified to do one of two things (or I can do something
similar in user space perhaps).

When G1 is pressed and M1 was last pressed (ie active, but not physically pressed) send events:
[[physically press G1 key]]
- M1 pressed
- G1 pressed
[[physically release G1 key]]
- G1 released
- M1 released

OR

assign count M keys * count G key number of unique keys so:
- M1 + G1 = 1
- M1 + G2 = 2
- M2 + G1 = 7
etc

I could do something similar in user space, but then I'd probably have to make the user space
tool handle the macros as well, whereas if done in kernel any tool like DE global shortcuts or
autokey etc would simply see the keys pressed and I could assign what I like.
```