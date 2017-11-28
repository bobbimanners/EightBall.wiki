This example shows how EightBall can support recursion.  I should point out that it is much better to do this kind of thing using iteration, but this is a fun simple example:

    pr.dec fact(3); pr.nl
    end

    sub fact(word val)
      pr.msg "fact("; pr.dec val; pr.msg ")"; pr.nl
      if val == 0
        return 1
      else
        return val * fact(val-1)
      endif
    return -1 ; ' Never get here

`fact(3)` calls `fact(2)`, which calls `fact(1)`, then finally `fact(0)`.