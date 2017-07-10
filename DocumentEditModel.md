# Colloborative document edtiting model

## Assumtions
1. Users may work on any document part without limitation.
1. Users may go offline and online at any time (loose and restore server connection) without interuptions in editing experience.
1. Changes from different users may arrive to the server in any order.
1. We should try to avoid confilicts (when one user overwrites changes made by others) as long as we can and merge changes smoothly.

## Implications

## Design decisions
1. We treat **document as a versioned object**. Each _change_ in a document _creates a_ new document _version_.
1. Document _version_ is sollely _based on_ a document _state_, in other words: a) identical changes results in identical document state and b) identical document states results in the same document version.
1. We derive document changes by comparing document states.
1. We keep (persist if necessary) only document states, not changes.
1. Create a separate **branch**(keep track of document versions) for each new user session.
1. Single **Master** branch to represent combined document states from user branches.
1. **Unidirectional data flow**: 1) User commit changes to his branch and push to the server, 2) server detects new version in a user branch, merge it into the master and notify clients of new version in master, 3) User client receives notification from server, pulls new version from master, compare the document states and merge changes into his branch (if necessary).
1. _Note #1: Representation of document history in memory might be truncated (or swapped out) as necessary after merge operations (by finding the nearest common ancestor for all tracking branches)._
1. _Note #2: As a side effect we may provide User the ability to disable auto-sync in either direction for a while and re-enable it later. Of course at a cost of possibly drastic subsequent merge._
1. We represent Document as an array of lines. Text line may be decomposed further into word nodes, which in turn might be represented as sequence of characters. Decomposition is driven by merge and conflict resolution process. _Note: this model might be extended to more complex document content representations._
1. Given two document states we may deduce set of changes necessary to get document from state A to state B, what is known to be an **Edit Script**. Deducing changes is a two stage process, see (Deducing changes). To get changes we compare head of the user branch with master's head against the nearest common ancestor. For each line from the common ancestor (base version) we get one of four edit operations from left and right: I(H) - insert content with hash value H, D() - delete line, C(H) - change line to a new content with hash H, N() - no operation. We have possible conflict in theses situations: L:I(h1)-R:I(h2), L:C(h1)-R:C(h2). For details, of merge conflict handling see (Conflict resolution model).

## Deducing changes from two document states
1) First stage - the line level, where lines are reduced to hash values. At this stage we do a *fuzzy* line comparision, by removing whitespace, punctuation and casting other simbols to lower case before hashing line (this is optimization to increase length of usefull common sequence to detect block movements). After that we compare two hash sequences to find the **LCS** (longest common sequence) and corresonding **SES** (shortest edit script) to detect line insertions/deletions. For the **LCS** we will use _["An O(ND) Difference Algorithm and Its Variations" by EUGENE W. MYERS](http://www.xmailserver.org/diff2.pdf)_ with optimizations proposed by _[Neil Fraser, Diff Strategies, 2006](https://neil.fraser.name/writing/diff/)_ article.
Immediate Delete-Insert edit sequence correspond to a line change. The same line changes in different branches indicates potential merge conflict which we will try solve later. At this stage our goal is to detect true line insertions and deletions.
2) Second stage - we repeat stage one but only for lines reported as unchanged hashing the actual line contet without modifications. After this stage we update Edit Script with more accurate line changes.

## Conflict resolution model
There are a few approaches to get changes for single document line: 1) we can try to get char-level diff directly for left and right changes and then compare resulting Edit Script. In case of massive changes this may result in what is known as semantic chaff. 2) get the diff on words level first to catch words insertions | deletions | movements and then in case of conflict on a word level get the char-level diff for those words. Right now it's not quite obvious which approach would work better. Post-processing clean-ups proposed by Neil Fraser seems to work really good in most cases. More over, since we are going to do frequent syncronization most of the time we could expect really small changes like single char insertion/deletion (exception may occur from cut&paste, select&delete operations). So I tend to start with approach 1) and move to the second if necessary.
Well, anyway, despite the fact we can detect and merge quite a lot changes like words insertions/deletions/movements and suffix/postfix changes, there are still might be conflicting changes. To deal with them we introduce two simple rules (may be we will find out more after some experience):
1. Longer edit is wins; i.e. change wich contains more changed chars is win.
1. First change wins; we will decide based on commit timestamp - who make changes first - that is a winner. 