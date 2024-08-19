# Windows Events

All events recorded by LunaJuice get sent to the Windows Event Log. To keep LunaJuice light and portable, no message text file is installed on the system, however one does exist in LunaLib's source for you to compile yourself if you wish. The following page outlines the fields for each type of event.

## Default Fields

All events recorded by LunaJuice contain five default fields. These, in order, are:
1. Process ID (base-10 integer)
2. Process image path
3. Parent process ID (base-10 integer)
4. The user that owns the current thread (in the format `domain\user`)
5. The parent process image path

In addition to this, each event defines its own fields as listed below.

## Event List

### Standard Input Read (256)

6. The content of the read buffer (can contain old data after a newline)

### Standard Output Write (257)

*Currently broken*

6. The content of the write buffer (can contain old data)

### Standard Error Write (258)

*Currently broken*

6. The content of the write buffer (can contain old data)

### Function Call (259)

*To be implemented*

### Spoofed Parent PID (260)

6. New process image
7. New process ID (base-10 integer)
8. New process command
9. Fake parent ID (base-10 integer)

### Process Create (261)

6. New process image
7. New process ID (base-10 integer)
8. New process command

### Privilege Adjust (262)

6. Operation (`added` or `removed`)
7. Privilege name (for example, `SeDebugPrivilege`)