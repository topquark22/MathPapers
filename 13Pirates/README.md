# 13 Pirates

![treasure chest and pirates](treasurechest.png)

## Problem

Thirteen pirates put their treasure in a chest. They decide that the
chest should be able to be opened if any majority of pirates agree,
but should not be able to be opened if any minority agree.

The pirates do not trust one another, so they consult a locksmith.
The locksmith puts a certain number of locks on the chest, such that
every lock must be opened in order to open the chest. He then
distributes keys to the pirates such that every pirate has some, but
not all, of the keys.

Any given lock may have multiple identical keys, but any given key
can open only one lock.

**What is the least number of locks required?**

## Solution

Generalize the problem to $2n+1$ pirates, where $n\geq 1$. A group of
$n$ pirates is a minority, and a group of $n+1$ pirates is a majority.

### Necessity

There must be at least

$$
\binom{2n+1}{n}
$$

locks.

For any given group of $n$ pirates, there must be some lock that
prevents that group from opening the chest (i.e., no member of the
group has a key to that lock). Otherwise, that minority could open
the chest.

If any lock prevents two different groups of $n$ pirates from
opening the chest, then it also prevents their union from opening
the chest, since none of the pirates in either group has a key to
that lock.

This union must contain at least $n+1$ pirates, since the groups are
distinct. Hence there is a majority that cannot open the chest,
a contradiction.

Therefore, each lock can prevent at most one subset of $n$ pirates
from opening the chest. There must be at least one lock per such subset.

### Sufficiency

The number of subsets of $n+1$ pirates is

$$
\binom{2n+1}{n+1}=\binom{2n+1}{n}.
$$

Assign the locks in one-to-one correspondence with these subsets.
For each lock, make $n+1$ copies of its key and give one copy to
each pirate in the corresponding subset.

Any subset of $n+1$ pirates can open every lock: for any given
lock, there are $n+1$ pirates with a copy of its key and only $n$
pirates without one. Thus at least one member of every majority
has a key to that lock.

No subset of $n$ pirates can open the chest, because together they
are missing exactly one type of key: the key assigned to the
complementary subset of $n+1$ pirates.

Thus the lower bound is attained.

### Answer

For thirteen pirates, $n=6$, so the minimum number of locks is

$$
\boxed{\binom{13}{6}=\binom{13}{7}=1716.}
$$
