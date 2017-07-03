## Basic assumptions
### First
We are going to solve the problem of collaborative _text_ file editing. That is content of the file is a _plain text_ or **mostly** text. **Mostly** text means it might be plain text + some formatting markup around a text.
### Second
Collaborative file editing - what does it means? Giving the common sense we may conclude that several people work on a content of the file to evolve and improve it. Successful collaboration means that people should have the minimal interference in their working, typically, working on _different_ parts of the content. So we may safely assume that people working collaboratively **do not have intention** _to screw up the work of others_. To achieve this people should **be aware of changes** made by other participants.
### Third
We are solving problem of **on-line** collaboration. So we should strive to share content updates with _minimal_ possible delays.

## Content Representation
We may represent text document with markup in a classical DOM tree structure with apparent object model:
![document model](_pics/doc-structure.png)

Almost the same model might be used for representing plain text file strcuture:
![plain text file model](_pics/text-structure.png)

Since the last model semantically equivalent to the previous _full_ DOM model but simplier we will use it further on. To represent changes made to the content and thus the tree structure we are going to use Decorators over DOM elements.

## Conflict Resolution
The best conflict resolution strategy is to avoid conflicts as long as it possible. Since in our porblem domain people age going to colloborate on-line we can avoid conflicts most of the time by allowing peoople to collaborate on different parts of content. **More over, we are going to share changes in near realtime manner**. Given the text file model the **text line(row)** seems to be most natural unit of a work split. Editing the same line of the text by two or more pepople is a nonsense. Note: _In case of a text document the paragrapth might be a good candidate for a work split._ 

To prevent unintentional editing of the same line by more then one person we should introduce the locking concept. When user place the cursor in a line, system should aquire a **Read lock** to indicate that user has *given attention* to this line of text(perhaps he is going to start making changes here). There are no restrictions on placing the *Read lock*. When user start typing on a line, system should try to upgrade *read lock* to a **write lock**. Only one *write lock* could be aquired on the given line. If the line already have a *write lock* for another user, system should indicate this to other users and don't allow them to make any changes. This is a *pessimistic* lock strategy that has a bad reputation. Proposed soluition is a **lock timeout** and **lock continuation** mechanisms. So while user is typing text in a line we send updates to the server to 1) share changes with others, 2) renew the lock we currently have. The same is applicable to the *read lock* as well - in might be renewed with cursor movement.

__*Note: we may allow multiple editing of the same line as a mental experiment, but then we will end up with a versioning of string parts and still can't avoid potential conflicts with no meanful aproach of its resolution. Apart from adding redundant complexity to the solution this aproach does not give us any significant benefits.*__

**So, the rules**
1. Mark lines of a text file with numbers
1. Indicate who are working on which line - icon column for each user to indicate the lock level user is holding for a line
1. Use meanful timeouts for each lock type and lock continuation on subsequent activities
1. Changes made by the other users should be visualised some how, perhaps colored; user color should be assigned randomly from a set of defined colors.
1. There should be a reasonable limit on the number of changes we keep track of for an edit session.

## Activities to track
1. Cursor movements to another line. I don't think it worth while to track cursor movements in a single line, but we may do so if necessary.
1. Text selection. Selection start is a good event candidate to aquire a *write lock*. Send selection updates on word boundary.
1. Delete, Back-space, new line and symbols typings. Send updates after word breaking symbols or on inactivity timeout.
1. New line should release lock from previous line and aquire a new one for a new line.

## Implementation approach
Develop message based protocol over websockets to support collaboration model above.