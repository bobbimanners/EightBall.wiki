### Whitespace, Semicolon Separators

EightBall code can be arranged however you wish.  For example, this:

    word w = 0; for w = 1 : 10; pr.dec w; pr.nl; endfor

is identical to this:

    word w = 0
    for w = 1 : 10
      pr.dec w; pr.nl
    endfor

Semicolons **must** be used to separate multiple statements on a line (even loop contructs as seen in the first example above.)

Indentation of the code (as shown in the examples in this Wiki) is optional, but encouraged.

### Comments

Comments are introduced by the single quote character.  A full line comment may be entered as follows:

    ' This is a comment

If you wish to comment after a statement, note that a semicolon is required to separate the statement and the comment:

    pr.msg "Hello there"; ' Say hello!!!
