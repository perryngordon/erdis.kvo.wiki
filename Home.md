Welcome to the erdis.kvo wiki!
___
mvp / poc / doing limited functionality 

currently only has some list functions
___
use nats request/reply function to call erdis.kvo which will operate on nats k/v value as if it were a list e.g. append, remove

---

todo: add list functions list_set(index), and list_get(index)

todo: add json dictionary functions

todo: add set functions 

todo: add sorted-set functions 

todo: add next round of better return codes and error catching

todo: logging

todo: debug flag

todo: [option ? to] enforce nats k/v "data type" using the k/v's key e.g. "my.stuff.list" vs "my.stuff.set" 

todo: implement option for k/v locking and/or update-collision detection  
