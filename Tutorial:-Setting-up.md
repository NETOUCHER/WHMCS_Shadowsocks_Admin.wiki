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
          QRcode::png("Fuck your self idiot.");
          exit;
        }

and delete the remark to enable the anti-abuse for your generator. The code in remark area could define the only domain to use the generator legally and all the visiting from the another domain will be blocked. A QR code which could be decoded to be a curse would be displayed to illegal visiting.