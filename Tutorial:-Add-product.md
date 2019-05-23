### Add product
In the "Module Settings" of a product, 

Module Name => "ShadowsocksAdmin"

Server Group => The one you just created.

Database => You need to create one by yourself on your MySQL server.

Encryption => What you'd like to use(be consistent with your ss-server end)

Initial port => This is the port for the first user in the selected table if no user exists. The port number assigned would be self-increment. 

Default Traffic(GiB) => If not specified in Configurable Options, this would be the fixed traffic for each billing cycle for every user.

Server List => The IP(s) or domain(s) of your shadowsocks server for this service. Will be displayed to clients and has nothing to do with the database. Use the semicolon in English (;) to divide if you have more than one.

### Bounus: Supported Configurable Options

<strong>Option Name</strong>: Traffic

<strong>Options format</strong>: {$n}G{any_text_or_not}

<strong>Example Options</strong>: 5G    10G(10% off)    20G Hot!

The module will check the value of the option named <strong>Traffic</strong>, then truncate the value by the first letter 'G'. The number before the letter 'G' would be used as the traffic(the traffic would be renewed when paying for the related invoice.)