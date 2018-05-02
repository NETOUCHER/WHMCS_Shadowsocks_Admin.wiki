# Installation Requirement
* WHMCS 7.x installed (Might be applicable to WHMCS 6, but not guaranteed.)
* PHP 5.6+ with PDO_MySQL, GD2 installed as PHP modules
* MySQL/MariaDB ___(latest version?)___ installed

# Installation steps
### Upload the files
Put all files of this module(SSAdmin.php and the directory /lib/) under {yourwhmcsrootdirectory}/modules/servers/SSAdmin/
### Activate the module
Before you could use the module, make necessary changes below:
edit the URL in <strong>shadowsocks.php</strong> on line <strong>647</strong> and line <strong>652</strong>

    $imgs .= '<img src="https://example.com/modules/servers/SSAdmin/lib/QR_generator/qrcode.php?text='.$output.'" />&nbsp;';

to ensure your QR code could be loaded.

Then you could edit the domain name from <strong>example.com</strong> to yours in <strong>lib/QR_generator/qrcode.php</strong>

    if(strpos($_SERVER['HTTP_REFERER'], 'example.com') == FALSE)
       {
          QRcode::png("Say something to the pirates.");
          exit;
        }

and delete the remark to enable the anti-abuse for your generator. The code in remark area could define the only domain to use the generator legally and all the visiting from another domain will be blocked. A QR code which could be decoded to be a curse would be displayed to illegal visiting.
### Adding servers & server group
Before you can add products, you need add servers.
Log in as admin, "Setup" - "Products/Services" - "Servers"
When adding the new server, the hostname and the IP address indicates the MySQL server which stores the shadowsocks database. In Server Details section, Type: ShadowsocksAdmin; Username and password matches the MySQL user of the related database. Leave "Access Hash" blank and do not tick the "Secure" checkbox.
(For shadowsocks-manyuser, the database is compatible with the SS-Panel's. You can check out the example at [https://github.com/NeToucher/shadowsocks-rm/tree/manyuser/shadowsocks](https://github.com/NeToucher/shadowsocks-rm/tree/manyuser/shadowsocks) )
Remember to add a server group for your server, with fill type: Add to the least full server. No matter how many customers you have, one server is enough (except you have multiple MySQL servers).
### Adding products
In the "Module Settings" of a product, 
Module Name => "ShadowsocksAdmin"
Server Group => The one you just created.
Database => You need to create one by yourself on your MySQL server.
Encryption => "aes-256-cfb"? "chacha20"? Choose what you'd like to use. Chacha20 needs to be installed manually.
Initial port => This is the port for the first user in the selected table if no user have been created. Otherwise the port will be the last port + 1
Default Traffic(GiB) => If not specified in Configurable Options, this would be the fixed traffic for each billing cycle for every user.
Server List => The IP(s) or domain(s) of your shadowsocks server for this service. Will be displayed to clients and has nothing to do with the database. Use the semicolon in English (;) to divide if you have more than one.
### Supported Configurable Options

<strong>Option Name</strong>: Traffic
<strong>Options format</strong>: {$n}G{any_text_or_not}
<strong>Example Options</strong>: 5G    10G(10% off)    20G Hot!

The module will query the value of the option named <strong>Traffic</strong>, then truncate the value by the first letter 'G'. The number before the letter 'G' would be recorded as the traffic(the traffic would be renewed when paying for the related invoice.)