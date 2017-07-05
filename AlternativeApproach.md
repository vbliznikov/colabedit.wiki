
# Conflict resolution model
This documents present a short outline of **version based approach** which is an slternative to the lock-based approach presented in  **[Problem analysis](Problem-analysis)** document. _Note: This approach borrows patterns and object model from **Git** dvcs._

Picture 1: ![text-file-representation](_pics/text-file-state.model.png)

## Ideas
1. Fast change detection based on object state hash _(Hash functions used should guarantee near zero collision rate)_.
1. Identical changes should result in identical hash, and thus this is not a conflict.
1. Merged object trees should have the same parent state. If not, we should find the common ancestor an try to rebase changes.
1. We start from lines. As soon authors change different lines we are fine and merge changes easily.
1. Ones line has a confilicting changes, i.e. two or more authors have changed the same line, we further break line into words and try to merge changes on words level. This works for cases when different words at different positions changed, but does not hanle cases with deletions and insertions, to solve this we may try text merge algorithm which will attempt to perform contextual merge based on common parts, see picture 2. 
1. After that, if we still have words conflict, we may try to apply the same approach to words going to the symbols level.

Picture 2 ![line merge contexts](_pics/context-mapping.model.png)

## Problems
We have two, not so easy, tasks at hand: 1) visualize changes from other collaborators in near realtime (i.e. as soon as possible), 2) perform smart and usefull merges on potentially conflicting changes (computation intensive operation). 

It seems that task2) should not be performed too often, perhaps it should be done explicitly... or at least at line level, not words or symbols. Another problem is how to show changes made by others, especially in the same line I'm working with. The first that comes to mind is just to split line and show others changes above, for example, see picture 3.

Picture 3 ![simultaneous line editing sessions](_pics/sync-line-edit.view.png)

