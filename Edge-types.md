Description of the type of edges currently supported. In doubt, refer to the following [file](https://github.com/CamFlow/camflow-dev/blob/dev/include/uapi/linux/provenance_types.h).

**string in configuration file/CLI** | **defined in #include<linux/provenance.h>** | description | prov type |
|------------------------------------|---------------------------------------------| ------------|-----------|
**unknown**|**RL_UNKNOWN**| used as default value should normally not appear |undefined
**write**|**RL_WRITE**| write information to an object | generatedBy
**read**|**RL_READ**| read information from an object| used
**create**|**RL_CREATE**| create a new object| generatedBy
**change**|**RL_CHANGE**| used for setuid| informedBy
**mmap_write**|**RL_MMAP_WRITE**| mmap with write privilege| generatedBy
**mmap_read**|**RL_MMAP_READ**| mmap with read privilege| used
**mmap_exec**|**RL_MMAP_EXEC**| mmap with exec privilege| used
**mmap**|**RL_MMAP**| mmap with exec privilege (inode to memory)| derivedFrom
**sh_write**|**RL_SH_WRITE**| conservatively assume write to shared memory (see [section 3](https://scholar.harvard.edu/files/tfjmp/files/socc-2017.pdf))| generatedBy
**sh_read**|**RL_SH_READ**| conservatively assume write to shared memory (see [section 3](https://scholar.harvard.edu/files/tfjmp/files/socc-2017.pdf))| used
**bind**|**RL_BIND**| socket bind| generatedBy
**connect**|**RL_CONNECT**| socket connect| generatedBy
**listen**|**RL_LISTEN**| socket listen| generatedBy
**accept**|**RL_ACCEPT**| socket accept| used
**open**|**RL_OPEN**| file open| used
**link**|**RL_LINK**| file link| generatedBy
**setattr**|**RL_SETATTR**| file set attribute (process to inode)| generatedBy
**setattr_inode**|**RL_SETATTR_INODE**| file set attribute (inode to attribute)| derivedFrom
**getattr**|**RL_GETATTR**| file get attribute| used
**setxattr**|**RL_SETXATTR**| file set extended attribute (process to inode) | generatedBy
**setxattr_inode**|**RL_SETXATTR_INODE**| file set extended attribute (inode to attribute) | derivedFrom
**getxattr**|**RL_GETXATTR**| file set extended attribute (process to inode) | used
**getxattr_inode**|**RL_GETXATTR_INODE**| file set extended attribute (inode to attribute) | derivedFrom


static const char RL_STR_VERSION []               = "version_entity";
static const char RL_STR_ACCEPT_SOCKET []         = "accept_socket";
static const char RL_STR_SETXATTR []              = "setxattr";
static const char RL_STR_SETXATTR_INODE []        = "setxattr_inode";
static const char RL_STR_RMVXATTR []              = "removexattr";
static const char RL_STR_RMVXATTR_INODE []        = "removexattr_inode";
static const char RL_STR_NAMED []                 = "named";
static const char RL_STR_NAMED_PROCESS []         = "named_process";
static const char RL_STR_EXEC []                  = "exec";
static const char RL_STR_EXEC_PROCESS []          = "exec_process";
static const char RL_STR_CLONE []                 = "clone";
static const char RL_STR_VERSION_PROCESS []       = "version_activity";
static const char RL_STR_SEARCH []                = "search";
static const char RL_STR_GETXATTR []              = "getxattr";
static const char RL_STR_GETXATTR_INODE []        = "getxattr_inode";
static const char RL_STR_LSTXATTR []              = "listxattr";
static const char RL_STR_READLINK []              = "readlink";
static const char RL_STR_SND []                   = "send";
static const char RL_STR_SND_PACKET []            = "send_packet";
static const char RL_STR_SND_UNIX []              = "send_unix";
static const char RL_STR_RCV []                   = "receive";
static const char RL_STR_RCV_PACKET []            = "receive_packet";
static const char RL_STR_RCV_UNIX []              = "receive_unix";
static const char RL_STR_PERM_READ[]              = "perm_read";
static const char RL_STR_PERM_WRITE[]             = "perm_write";
static const char RL_STR_PERM_EXEC[]              = "perm_exec";
static const char RL_STR_TERMINATE_PROCESS[]      = "terminate";
static const char RL_STR_CLOSED[]						      = "closed";
static const char RL_STR_ARG[]						        = "arg";
"env";
"log";