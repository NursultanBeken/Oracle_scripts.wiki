SGA memory is shared across all background and foreground
processes; PGA memory can be accessed only by the foreground process of
the session to which it has been allocated. Both SGA and PGA memory can
be automatically managed.

The data dictionary is a set of tables stored within the database

The SGA contains three
mandatory data structures:
• The database buffer cache
• The log buffer
• The shared pool
It may, optionally, also contain
• A large pool
• A Java pool
• A Streams pool



The size of the log buffer is static, fixed at instance startup. It
cannot be automatically managed.


The shared pool contains
• The library cache
• The data dictionary cache
• The PL/SQL area
• The SQL query and PL/SQL function result cache

When will LGWR flush the log buffer to disk? On COMMIT; when
the buffer is one-third full; just before DBWn writes.

When do full checkpoints occur? Only on request, or as part of an
orderly database shutdown.

What three file types must be present in a database? The
controlfile, the online redo log files, and any number of datafiles.

Every database must have at least two online redo log file groups
to function. Each group should have at least two members for safety.

Server processes read from the datafiles; DBWn writes to
datafiles.

SYSDBA and SYSOPER are not users; they are privileges that can
be granted to users. By default, only user SYS has these privileges until they
are deliberately granted to other users.  


Which protocols can Oracle Net 11g use?  
TCP SDP TCP with secure sockets  Named Pipes  

Multiple listeners can share one network interface card.  
Many listeners can shared one address, if they use different ports.    

Stack space is not part of the UGA and therefore does not go into
the SGA  
Oracle will spawn additional shared servers on demand.  
Dispatchers don’t handle the work of users’ requests; they only interface
between user processes and queues.  
Listeners load-balance connections across dispatchers.  