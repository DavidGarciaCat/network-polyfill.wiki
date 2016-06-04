You will need to load the DNS Black List service via `use` statement:

```
use DavidGarciaCat\NetworkPolyfill\DNSBL\DNSBL;
```

Then you will need to create a new DNS Black List resource:

```
$dnsbl = new DNSBL();
```

By default this service will check all hosts in 5 Black List services:
- Barracuda Central (b.barracudacentral.org)
- Spam Cannibal (bl.spamcannibal.org)
- Spam Cop (bl.spamcop.net)
- Spam Haus (zen.spamhaus.org)
- Sorbs DNS (dnsbl.sorbs.net)

However, if you want to add new black list services you can manage all of them using these methods:

```
// Add the provided black list domain
$dbsbl->addBlacklist('blacklist.domain.com');

// Removes the provided black list domain
$dnsbl->removeBlacklist('blacklist.domain.com');

// Add (not replace) all provided blacklist services
$dnsbl->setBlacklists(['blacklist1.domain.com', 'blacklist2.domain.com']);

// Get an array with all blacklist services we will use
$blacklists = $dnsbl->getBlacklists();
```

Then we will need to define a new domain or IP address to be checked:

```
// We can check all A DNS records for the given domain:
// google.com => A DNS => 216.58.198.78
$dnsbl->parseADnsRecords('google.com');

// We can check all MX DNS records for the given domain:
// google.com => MX DNS => aspmx.l.google.com => 209.85.202.26
// ...
$dnsbl->parseMxDnsRecords('google.com');

// We can check all IPv4 A DNS records and all included domains for the given domain:
// google.com => TXT DNS => v=spf1 include:_spf.google.com ~all => include:_spf.google.com => [
//     include:_netblocks.google.com => [
//         ip4:64.18.0.0/20
//         ip4:64.233.160.0/19
//         ip4:66.102.0.0/20
//         ip4:66.249.80.0/20
//         ip4:72.14.192.0/18
//         ip4:74.125.0.0/16
//         ip4:108.177.8.0/21
//         ip4:173.194.0.0/16
//         ip4:207.126.144.0/20
//         ip4:209.85.128.0/17
//         ip4:216.58.192.0/19
//         ip4:216.239.32.0/19
//     ]
//     include:_netblocks2.google.com => ...
//     include:_netblocks3.google.com => ...
// ]
$dnsbl->parseSpfDnsRecords('google.com');
```

An alternative way to manage all these 3 cases is calling this method:
```
// If we call the DNSBL::parseDnsRecords() method we will call those 3 methods automatically:
// - DNSBL::parseADnsRecords()
// - DNSBL::parseMxDnsRecords()
// - DNSBL::parseSpfDnsRecords()
$dnsbl->parseDnsRecords('google.com');
```

> **BE CAREFUL**
>
> As you have seen on this example, if we load a SPF record that includes several IP Addresses (with their network masks, like `xxx.xxx.xxx.xxx/28`) the SPF process will calculate all possible host IP Addresses, so we will check 14 IP Addresses on 5 Blacklist services.
>
> The bigger the range of IP Addresses to be checked, the longer the process will need to run. If you are not sure if you need to check all SPF records, a better option for you may be the A and MX records.
>
> Please note the SPF record is the one that are using the Mail Servers to know if an email has come from a valid IP Address, so if you want to check all possible IPv4 Addresses (provided by SPF records) be ready to launch a process that may need more than 1 hour to check all addresses.

Once we have added all expected domains and IP addresses, we can launch the blacklist check:

```
$dnsbl->runBlacklistChecks();
```

When the process finishes we can get all check records calling this method:

```
// This method will return an associative array like this one:
// [
//     "ip_address" => [
//         "dns" => "Reverse IP Address DNS Name",
//         "blacklisted" => true,
//         "blacklists" => [
//             "blacklist_1" => false,
//             "blacklist_2" => false,
//             "blacklist_3" => true,
//         ],
//     ],
//     ...
// ]
$results = $dnsbl->getResults();
```

If you want to get basic metrics about the process we have run, you can call these methods:

```
// Get the number of checks we processed (each IP Address for each Blacklist service)
$totalChecks = $dnsbl->getTotalChecks();

// Get the number of times a blacklist flag has been detected
$totalBlacklists = $dnsbl->getTotalBlacklists();

// Get the percentage of options to be flagged as SPAM by the recipient's Mail Server:
$percentage = $dnsbl->getBlacklistPercentage();
```