* I had at first misunderstood the process and setup dhcp management through fs01 instead of ad02
* after this I had dhcp through both ad02 and fs01 at the same time which meant that neither was actually managing dhcp. This was fixed by removing fs02 as a dhcp manager and setting up ad02
* Whilst setting up different dhcp managers some did not properly authenticate during file configuration and thus I used the domain base administrator instead of the paul.jones-adm account to authenticate which solved the issue.
* not using the proper information for scope configuration including:
* * the wrong dns address
* * not changing the subnet to match the proper subnet
* * using the wrong gateway address.
