The best method is to use Corosync as distributed by one of the [Linux vendors](archive-linux-vendors) that distribute Corosync. If your Linux vendor doesn't distribute Corosync, it is possible to install Corosync from the autotools build system:

Note Corosync defaults to building with NSS support. If you don't want or don't have NSS, you can use the –disable-nss flag to configure below.

    [sdake@shih trunk]$ ./configure
    {bunch of stuff happens}
    [sdake@shih trunk]$ make install

Make sure to copy /etc/corosync/corosync.conf.example to /etc/corosync/corosync.conf and modify it for your local system.

Now Corosync should be ready to use.
