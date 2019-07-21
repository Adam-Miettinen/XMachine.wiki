Use one XDomain, dispose if completely done. 

Can reuse XReaders/XWriters, but this will persist objects written/read as references -- better to let them be garbage collected.

## Threading

XDomain is thread safe,  but each XReader / XWriter is not.