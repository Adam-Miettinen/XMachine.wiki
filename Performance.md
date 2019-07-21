Use one XDomain, dispose if completely done. 

XDomain is thread safe,  but each reader/writer is not. 

Can reuse XReaders/XWriters, but this will persist objects written/read as references -- better to let them be garbage collected.