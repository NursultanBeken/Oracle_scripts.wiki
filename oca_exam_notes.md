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

### quota  
A quota is the amount of space in a tablespace that the schema objects of a user are
allowed to occupy. You can create objects and allocate extents to them until the quota
is reached. If you have no quota on a tablespace, you cannot create any objects at all.
Quotas can be changed at any time by an administrator user with sufficient privileges.
If a user’s quota is reduced to below the size of their existing objects (or even reduced
to zero), the objects will survive and will still be usable, but they will not be permitted
to get any bigger.  

Enable Oracle-Managed Files for datafile creation:  
 ALTER SYSTEM SET DB_CREATE_FILE_DEST = '/u01/app/oracle/oradata/oca12c/';

because LGWR always writes ahead of DBWn, and because it  
writes in real time on commit, there will always be enough information in the redo  
stream to reconstruct any committed changes that had not been written to the datafiles,  
and to roll back any uncommitted changes that had been written to the data files.  
This instance recovery mechanism of redo and rollback makes it absolutely impossible  
to corrupt an Oracle database—so long as there has been no physical damage.  
## The PMON
background process periodically polls all the server processes, to ascertain the state of the  
session. If a server process reports that it has lost contact with its user process, PMON will  
tidy up. If the session were in the middle of a transaction, PMON will roll back the  
transaction and release any locks held by the session. Then it will terminate the server  
process and release the PGA back to the operating system.  