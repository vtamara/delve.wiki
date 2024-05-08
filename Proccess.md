To build we think it should work:

        make build

Porting the handling of process from FreeBSD to OpenBSD (copying pkg/proc/native/proc_freebsd.go to pkg/proc/native/proc_openbsd.go) has challenges:

* Entry point of a running process as we think should be returned by the function `func (dbp *nativeProcess) EntryPoint() (uint64, error)`
  We notice that in FreeBSD it uses `procstat_open_sysctl` that is not available in OpenBSD.
  In OpenBSD we notice that:
    * `/usr/include/sys/exec_elf.h` has the structure Elf64_Hdr with `Elf64_Addr»·e_entry;»·»·/* entry point */`  but it would give information of the executable file not of a running process.
    * `procman` can give information of a running process, but it requires being run with doas and having `kern.allowkmem=1` in `/etc/sysctl.conf`.   For example running `doas procmap -p 58464` where 58464 is a go process, will output a lot of memory mappings 
       including two mappings with `--x--Ip+`:

          Start            End                 Size  Offset           rwxSeIpc  RWX  I/W/A Dev     Inode - File
          ...
          00000000014de000-00000000025f9fff   17520k 00000000012dd000 --x--Ip+ (rwx) 1/0/0 04:06 4069441 - /home -unknown-  [0xfffffd8192ba16c0]
          ...
          000000022d3d8000-000000022d3ddfff      24k 0000000000004000 --x--Ip+ (rwx) 1/0/0 04:03 1270325 - /usr/lib/libpthread.so.27.1 [0xfffffd826f99c3a8]
          ...

      and the first one seems to be the memory address of the executable mapping
    * `gdb` is able to debug a running process, so it should be able to retrieve the entry point of a process