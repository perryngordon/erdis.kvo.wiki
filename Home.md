Welcome to the erdis.kvo wiki!
___
mvp / poc; 

doing limited functionality for lists
___
use nats request/reply function to call erdis.kvo which will operate on nats k/v value as if it were a list (append, remove, find) 


currently no k/v locking or update-collision detection is implemented, so if mutiple updates to the same k/v key happen close in time it is possible only one of them will get persisted

---

todo: add jetstream flag to enable listening on a pull consumer thus allowing erdis.kvo to have multiple instances running and working as a queue group

todo: add flag to set a custom subject 

todo: debug flag

todo: add set functions


 
