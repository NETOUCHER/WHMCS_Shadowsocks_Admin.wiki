### Activate the module
Before you could use the module, make necessary changes below:
edit the URL in <strong>shadowsocks.php</strong> to your domain:

    `$imgs .= '<img src="https://example.com/modules/servers/SSAdmin/lib/QR_generator/qrcode.php?text='.$output.'" />&nbsp;';`

to ensure your QR code could be loaded.

Then you could edit the domain name from <strong>example.com</strong> to yours in <strong>lib/QR_generator/qrcode.php</strong>

`    if(strpos($_SERVER['HTTP_REFERER'], 'example.com') == FALSE)`
       `{`
          `QRcode::png("Say something to the pirates.");`
          `exit;`
        `}`

and de-comment them to enable the anti-abuse for your generator. The code which was commented would define the only domain be able to use the generator and block all the other visitors. 