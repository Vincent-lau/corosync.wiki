### How do I report a crash to the mailing list?

There are two critical components the Corosync developers need when analyzing a crash.

The first component is the flight record. If Corosync segfaults, it creates a record of many events leading up to the crash. This flight record gives the developers an idea of the order of events in the system that led to the crash.

    # corosync-fplay > /tmp/fplay.txt

Attach fplay.txt to your bug report that you send to the mailing list.

The second component is a backtrace of the offending code. Essentially we need a thread apply all bt operation applied to the core file and corosync binary installed on your system. An example is shown below:

In /var/lib/corosync, there should be a core file:

    root@bigiron sdake]# ls -l /var/lib/corosync
    total 36696
    -rw------- 1 root root 36548608 2010-03-31 13:25 core.22926
    -rwx------ 1 root root  1003524 2010-03-31 13:25 fdata

    [root@bigiron sdake]# gdb /usr/sbin/corosync /var/lib/corosync/core.22926
    GNU gdb (GDB) Fedora (6.8.50.20090302-33.fc11)
    Copyright (C) 2009 Free Software Foundation, Inc.
    License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
    This is free software: you are free to change and redistribute it.
    There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
    and "show warranty" for details.
    This GDB was configured as "i586-redhat-linux-gnu".
    For bug reporting instructions, please see:
    <http://www.gnu.org/software/gdb/bugs/>...
    [New Thread 22928]
    [New Thread 22929]
    
    warning: Can't read pathname for load map: Input/output error.
    
    warning: .dynamic section for "/lib/libc.so.6" is not at the expected address
    
    warning: difference appears to be caused by prelink, adjusting expectations
    Reading symbols from /usr/lib/libtotem_pg.so.4...done.
    Loaded symbols for /usr/lib/libtotem_pg.so.4
    Reading symbols from /usr/lib/liblogsys.so.4...done.
    Loaded symbols for /usr/lib/liblogsys.so.4
    Reading symbols from /usr/lib/libcoroipcs.so.4...done.
    Loaded symbols for /usr/lib/libcoroipcs.so.4
    Reading symbols from /lib/librt.so.1...done.
    Loaded symbols for /lib/librt.so.1
    Reading symbols from /lib/libpthread.so.0...done.
    Loaded symbols for /lib/libpthread.so.0
    Reading symbols from /lib/libdl.so.2...done.
    Loaded symbols for /lib/libdl.so.2
    Reading symbols from /lib/libc.so.6...done.
    Loaded symbols for /lib/libc.so.6
    Reading symbols from /lib/libssl3.so...Reading symbols from /usr/lib/debug/lib/libssl3.so.debug...done
    done.
    Loaded symbols for /lib/libssl3.so
    Reading symbols from /lib/libsmime3.so...Reading symbols from /usr/lib/debug/lib/libsmime3.so.debug...done.
    done.
    Loaded symbols for /lib/libsmime3.so
    Reading symbols from /lib/libnss3.so...Reading symbols from /usr/lib/debug/lib/libnss3.so.debug...done.
    done.
    Loaded symbols for /lib/libnss3.so
    Reading symbols from /lib/libnssutil3.so...Reading symbols from /usr/lib/debug/lib/libnssutil3.so.debug...done.
    done.
    Loaded symbols for /lib/libnssutil3.so
    Reading symbols from /lib/libplds4.so...Reading symbols from /usr/lib/debug/lib/libplds4.so.debug...done.
    done.
    Loaded symbols for /lib/libplds4.so
    Reading symbols from /lib/libplc4.so...Reading symbols from /usr/lib/debug/lib/libplc4.so.debug...done.
    done.
    Loaded symbols for /lib/libplc4.so
    Reading symbols from /lib/libnspr4.so...Reading symbols from /usr/lib/debug/lib/libnspr4.so.debug...done.
    done.
    Loaded symbols for /lib/libnspr4.so
    Reading symbols from /lib/ld-linux.so.2...done.
    Loaded symbols for /lib/ld-linux.so.2
    Reading symbols from /usr/libexec/lcrso/objdb.lcrso...done.
    Loaded symbols for /usr/libexec/lcrso/objdb.lcrso
    Reading symbols from /usr/libexec/lcrso/coroparse.lcrso...done.
    Loaded symbols for /usr/libexec/lcrso/coroparse.lcrso
    Reading symbols from /lib/libnss_files.so.2...done.
    Loaded symbols for /lib/libnss_files.so.2
    Reading symbols from /lib/libsoftokn3.so...Reading symbols from /usr/lib/debug/lib/libsoftokn3.so.debug...done.
    done.
    Loaded symbols for /lib/libsoftokn3.so
    Reading symbols from /usr/lib/libsqlite3.so.0...done.
    Loaded symbols for /usr/lib/libsqlite3.so.0
    Reading symbols from /lib/libfreebl3.so...Reading symbols from /usr/lib/debug/lib/libfreebl3.so.debug...done.
    done.
    Loaded symbols for /lib/libfreebl3.so
    Reading symbols from /usr/libexec/lcrso/service_ckpt.lcrso...done.
    Loaded symbols for /usr/libexec/lcrso/service_ckpt.lcrso
    Reading symbols from /usr/libexec/lcrso/service_evs.lcrso...done.
    Loaded symbols for /usr/libexec/lcrso/service_evs.lcrso
    Reading symbols from /usr/libexec/lcrso/service_cfg.lcrso...done.
    Loaded symbols for /usr/libexec/lcrso/service_cfg.lcrso
    Reading symbols from /usr/libexec/lcrso/service_cpg.lcrso...done.
    Loaded symbols for /usr/libexec/lcrso/service_cpg.lcrso
    Reading symbols from /usr/libexec/lcrso/service_confdb.lcrso...done.
    Loaded symbols for /usr/libexec/lcrso/service_confdb.lcrso
    Reading symbols from /usr/libexec/lcrso/service_pload.lcrso...done.
    Loaded symbols for /usr/libexec/lcrso/service_pload.lcrso
    Reading symbols from /usr/libexec/lcrso/vsf_quorum.lcrso...done.
    Loaded symbols for /usr/libexec/lcrso/vsf_quorum.lcrso
    Reading symbols from /lib/libgcc_s.so.1...done.
    Loaded symbols for /lib/libgcc_s.so.1
    Core was generated by `corosync -f'.
    Program terminated with signal 11, Segmentation fault.
    #0  __kernel_vsyscall () at arch/x86/vdso/vdso32/int80.S:16
    16		ret
    
    Run the command:
    (gdb) thread apply all bt
    
    Thread 3 (Thread 22929):
    #0  __kernel_vsyscall () at arch/x86/vdso/vdso32/int80.S:16
    #1  0x005bd245 in sem_wait@@GLIBC_2.1 () from /lib/libpthread.so.0
    #2  0x0804e100 in corosync_exit_thread_handler (arg=0x0) at main.c:181
    #3  0x005b6935 in start_thread () from /lib/libpthread.so.0
    #4  0x001ee94e in clone () from /lib/libc.so.6
    
    Thread 2 (Thread 22928):
    #0  __kernel_vsyscall () at arch/x86/vdso/vdso32/int80.S:16
    #1  0x001e4396 in poll () from /lib/libc.so.6
    #2  0x080513b1 in prioritized_timer_thread (data=0x0) at timer.c:127
    #3  0x005b6935 in start_thread () from /lib/libpthread.so.0
    #4  0x001ee94e in clone () from /lib/libc.so.6
    
    Thread 1 (Thread 22926):
    #0  __kernel_vsyscall () at arch/x86/vdso/vdso32/int80.S:16
    #1  0x001e4396 in poll () from /lib/libc.so.6
    #2  0x0086f9c3 in poll_run (handle=7417221384171945984) at coropoll.c:379
    #3  0x0804cc16 in main (argc=2, argv=0xbfdcfc34, envp=0xbfdcfc40)
        at main.c:1648
    (gdb) 
