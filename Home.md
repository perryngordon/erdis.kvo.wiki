Welcome to the erdis.kvo wiki!

mvp / poc; python for now, go later

doing limited functionality for lists, and maybe sets 

use nats request/reply function to call erdis.kvo which will operate on nats k/v value as if it were a list (append, remove, etc) , an error will be returned if the value cannot be cast as a list

no k/v locking or update-collision detection implemented atm, so if mutiple updates to the same k/v key happen close in time it is possible only one of them will get persisted



 
