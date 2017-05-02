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