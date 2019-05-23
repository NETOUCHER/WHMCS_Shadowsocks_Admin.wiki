### Add server & server group
Before you can add products, you need add servers.

Log in as admin, "Setup" - "Products/Services" - "Servers"

When adding the new server, the hostname and the IP address indicates the MySQL server which stores the shadowsocks database. In Server Details section, Type: ShadowsocksAdmin; Username and password matches the MySQL user of the related database. Leave "Access Hash" blank and do not tick the "Secure" checkbox.

For shadowsocks-manyuser, the database is compatible with the SS-Panel's. You can check out the example at [https://github.com/NeToucher/shadowsocks-rm/tree/manyuser/shadowsocks](https://github.com/NeToucher/shadowsocks-rm/tree/manyuser/shadowsocks)

Remember to add a server group for your server, with fill type: **Add to the least full server**. No matter how many customers you have, one server will be enough for each MySQL server.