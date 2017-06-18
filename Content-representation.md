# Content representation
We may represent text document with markup in a classical DOM tree structure with apparent object model:

![document model](_pics/doc-structure.png)

Almost the same model might be used for representing plain text file strcuture:

![plain text file model](_pics/text-structure.png)

Since the last model semantically ecvivalent to the previous _full_ DOM model but simplier we will use it further on. To represent changes made to the conent and thus the tree strcuture we are going to use Decorators over DOM elements.


