# Problem Analysis

## Basic assumptions
### First
We age going to solve the problem of collaborative _text_ file editing. That is content of the file is a _plain text_ or **mostly** text. **Mostly** text means it might be plain text + some formatting markup around a text.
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
