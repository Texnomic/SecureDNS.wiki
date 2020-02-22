# Introduction
This is a list of all Record Types aka Resource Records (RRs) which are permissible in the Zone Files. It also contains pseudo-RRs.

SecureDNS aims to support **All Resource Records** regardless of being deprecated or not. Accordingly, this table shows the up-to-date status of supported RRs in the latest `master` branch.

## Records
| Type | Code | Supported | Description | 
| :---: | :---: | :---:  | :--- |
| `A` | `1` | `Yes` | IPv4 Address |
| `NS` | `2` | `Yes` | Authoritative Name Server |
| `MD` | `3` | `Yes` | Mail Destination |
| `MF` | `4` | `Yes` | Mail Forwarder  |
| `CNAME` | `5` | `Yes` | Canonical Name for An Alias |
| `SOA` | `6` | `Yes` | Marks The Start of A Zone of Authority |
| `MB` | `7` | `Yes` | Mailbox Domain  |
| `MG` | `8` | `Yes` | Mail Group Member  |
| `MR` | `9` | `Yes` | Mail Rename Domain Name  |
| `NULL` | `10` | `Yes` | RFC 1035 |
| `WKS` | `11` | `Yes` | A Well Known Service Description  |
| `PTR` | `12` | `Yes` | Pointer Record  |
| `HINFO` | `13` | `Yes` | Host Information Resource Record  |
| `MX` | `15` | `Yes` | Mail Exchange  |
| `TXT` | `16` | `Yes` | Text Record  |
| `RP` | `17` | `No` | Responsible Person  |
| `AFSDB` | `18` | `No` | AFS Database Record  |
| `X25` | `19` | `No` | Public Switched Data Network (PSDN) Address Number |
| `ISDN` | `20` | `No` | Integrated Services Digital Network (ISDN) Telephone Number |
| `RT` | `21` | `No` | Route Through  |
| `NSAP` | `22` | `No` | Network Service Access Point (NSAP) Address  |
| `NSAP_PTR` | `23` | `No` | Network Service Access Point (NSAP) Pointer  |
| `SIG` | `24` | `No` | Signature Record  |
| `Key` | `25` | `No` | Key Record  |
| `PX` | `26` | `No` | MIXER Conformant Global Address Mapping  |
| `GPOS` | `27` | `No` | Geographical Position  |
| `AAAA` | `28` | `Yes` | IPv6 Address  |
| `LOC` | `29` | `Yes` | Location Record  |
| `NXT` | `30` | `No` | RFC 3755  |
| `EID` | `31` | `No` | Endpoint Identifier  |
| `NIMLOC` | `32` | `No` | Nimrod Locator  |
| `SRV` | `33` | `Yes` |  Service Locator  |
| `ATMA` | `34` | `No` |  Asynchronous Transfer Mode Address  |
| `NAPTR` | `35` | `Yes` |  Naming Authority Pointer  |
| `KX` | `36` | `No` |  Key Exchanger  |
| `CERT` | `37` | `No` |  Certificate Record  |
| `A6` | `38` | `No` |  Service Locator  |
| `DNAME` | `39` | `No` |  Non-Terminal DNS Name Redirection  |
| `SINK` | `40` | `No` |  Kitchen Sink  |
| `OPT` | `41` | `Yes` |  Option  |
| `APL` | `42` | `No` |  Address Prefix List  |
| `DS` | `43` | `No` |  Delegation Signer  |
| `SSHFP` | `44` | `No` |  SSH Public Key Fingerprint  |
| `IPSECKEY` | `45` | `No` |  IPsec Key  |
| `RRSIG` | `46` | `Yes` |  DNSSEC Signature  |
| `NSEC` | `47` | `Yes` |  Next Secure Record  |
| `DNSKEY` | `48` | `Yes` |  DNS Key  |
| `DHCID` | `49` | `No` |  DHCP Identifier  |
| `NSEC3` | `50` | `No` |  Next Secure Record Version 3  |
| `NSEC3PARAM` | `51` | `No` |  NSEC3 Parameters  |
| `TLSA` | `52` | `No` |  TLSA Certificate Association  |
| `SMIMEA` | `53` | `No` |  S/MIME Certificate Association  |
| `HIP` | `55` | `No` |  Host Identity Protocol  |
| `NINFO` | `56` | `Yes` |  Host Information  |
| `RKEY` | `57` | `No` |  N/A  |
| `CDS` | `59` | `No` |  Child DS  |
| `CDNSKEY` | `60` | `No` |  N/A  |
| `OPENPGPKEY` | `61` | `No` |  OpenPGP Public Key  |
| `SPF` | `99` | `No` |  N/A  |
| `UINFO` | `100` | `No` |  N/A  |
| `UID` | `101` | `No` |  N/A  |
| `GID` | `102` | `No` |  N/A  |
| `UNSPEC` | `103` | `No` |  N/A  |
| `TKEY` | `249` | `No` |  Transaction Key  |
| `TSIG` | `250` | `No` |  Transaction Signature  |
| `IXFR` | `251` | `No` |  Incremental Zone Transfer  |
| `AXFR` | `252` | `No` |  Authoritative Zone Transfer  |
| `MAILB` | `253` | `No` |  N/A  |
| `MAILA` | `254` | `No` |  N/A  |
| `ANY` | `255` | `No` |  All Cached Records  |
| `URI` | `256` | `No` |  Uniform Resource Identifier  |
| `CAA` | `257` | `No` |  Certification Authority Authorization  |
| `AVC` | `258` | `No` |  Application Visibility and Control  |
| `DOA` | `259` | `No` |  Digital Object Architecture  |
| `AMTRELAY` | `260` | `No` |  Automatic Multicast Tunneling Relay  |
| `TA` | `32768` | `No` |  DNSSEC Trust Authorities  |
| `DLV` | `32769` | `No` |  DNSSEC Lookaside Validation  |