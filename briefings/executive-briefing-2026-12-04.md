# Executive cyber briefing: Nov 27 – Dec 4, 2026

Generated Dec 4, 2026, CST.

Prepared for John Barbagallo. AI-accelerated intrusions, two large consumer breaches and six new CISA KEV entries defined the week; times are Central (CST).

## Executive summary

CISA confirmed on Dec 1 that it has responded to numerous incidents in which attackers used AI-driven offensive frameworks against federal, state and critical-infrastructure targets, and several of the week's disclosures fit that pattern: Global Affairs Canada, DoorDash and the GreyNoise-tracked campaign against Check Point management servers. Reuters also reported a breach of the US Air Force's Cloud One platform on Nov 27.

The largest consumer exposures were Woolworths (up to 14 million records, Dec 4) and Osaic Wealth (3.3 million people, disclosed Dec 2). Foxconn confirmed an intrusion after WhiteArmor demanded $15 million by Dec 19, and Accenture confirmed a limited incident tied to one client.

CISA added six CVEs to its exploited-vulnerabilities catalog in the window; the open federal deadlines are TYPO3 on Dec 14 and Acronis Backup on Dec 17. Separately, Cleo's all-customer SFTP outage on Dec 2 was posted only after it had resolved.

> **What needs a decision this week:** Confirm that Acronis Backup for cPanel/Plesk, TYPO3, Rejetto HFS, GeoServer and Drupal are patched or not in use, and that Entra device-code sign-in is blocked where it is not needed.

## Major cyber incidents overview

Most serious first. Ongoing means still under investigation or still affecting service; resolved means contained.

| Date | Incident | Summary | Location | Status | Source |
|---|---|---|---|---|---|
| Oct 2 – Nov 2 (KEV Nov 30) | GT13 campaign against Check Point management servers | GreyNoise reports AI-enabled tooling used against at least 22 organizations, with data collected from 24 compromised Check Point Security Management servers; it believes the access persists. | Global | Ongoing | [SecurityWeek](https://www.securityweek.com/check-point-security-management-servers-hacked-in-ai-assisted-campaign/) |
| Oct 22 – Nov 25 (disclosed Dec 3) | DoorDash | Attackers used automated AI tools to exploit a vulnerability and reach mostly contact data; no passwords, card or full bank data, and the hole has been patched. | Not stated | Resolved (contained) | [BleepingComputer](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/) |
| November (reported Dec 3) | Device-code phishing against Microsoft Entra | Huntress counted 468 rogue device registrations across 305 organizations, which keep access after a password reset until the device is removed. | Global | Ongoing | [BleepingComputer](https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants/) |
| Nov 1–9 (disclosed Dec 2) | Osaic Wealth | Attackers accessed client systems and exposed names, SSNs and account numbers of 3,336,120 people; the company says it has secured its systems and is offering monitoring. | United States | Resolved (contained) | [SecurityWeek](https://www.securityweek.com/osaic-wealth-data-breach-affects-3-3-million-individuals/) |
| Since about Nov 16 | US Department of Agriculture | A cyber incident took farm loan and payment systems offline; as of Dec 1 USDA had not confirmed nationwide restoration. | United States | Ongoing | [Breach News](https://breachnews.com/cyber-attacks/usda-payments-system-breach/) |
| Nov 22 (disclosed Nov 30) | CHU de Bordeaux hospital | The hospital confirmed about 30 GB of sensitive patient data was taken in the Nov 22 attack and warned patients about scams. | France | Ongoing | [Sud Ouest](https://www.sudouest.fr/gironde/cyberattaque-au-chu-de-bordeaux-on-connait-l-etendue-des-donnees-exfiltrees-par-les-pirates-31728263.php) |
| Nov 25 (disclosed Dec 1–2) | Global Affairs Canada, export-permit system (NEXCOL) | An AI-enabled attack took about 125,000 documents affecting roughly 4,600 people and organizations; the defence minister says it is contained. | Canada | Resolved (contained) | [Canada.ca](https://www.canada.ca/en/global-affairs/news/2026/12/update-on-the-global-affairs-canada-cyber-security-breach.html) |
| Nov 25–30 | easyDNS | Attackers entered its AWS account through an internal monitoring system; about 100,000 users were notified and some customers' AWS keys were used without authorization. | Canada | Resolved (contained; customers rotating keys) | [BleepingComputer](https://www.bleepingcomputer.com/news/security/easydns-data-breach-exposes-customer-personal-info-aws-keys/) |
| Nov 27 | US Air Force Cloud One | Reuters sources say hackers reached the control plane of the Air Force's flagship cloud platform; migrations were paused and Cyber Command was called in, and the attacker and any data theft are unconfirmed. | United States | Ongoing (investigating) | [CNBC / Reuters](https://www.cnbc.com/2026/11/27/hackers-breach-us-air-force-flagship-cloud-one-computing-platform.html) |
| Nov 27 – Dec 2 | Octopus Cards | About 600,000 payee records and about 700 identity-document copies were accessed; Octopus has found no customer financial loss. | Hong Kong | Ongoing | [Octopus press release](https://www.octopus.com.hk/en/corporate/media/press-releases/2026/20261202.html) |
| Nov 29 – Dec 2 | Foxconn (Hon Hai) | Foxconn confirmed that attackers broke into some IT systems after WhiteArmor demanded $15 million; operations are reported as normal. | Taiwan | Ongoing | [The Register](https://www.theregister.com/cyber-crime/2026/12/03/foxconn-confirms-cyberattack-as-extortion-crew-demands-15m/5314238) |
| Nov 30 | Pacific Blue Cross | Health-benefits provider with about 1.7 million members had its website and some systems taken offline; dental direct billing returned Dec 2 and data access is not confirmed. | Canada (British Columbia) | Ongoing | [BleepingComputer](https://www.bleepingcomputer.com/news/security/insurance-provider-pacific-blue-cross-investigates-cyberattack/) |
| Dec 1 | CISA advisory on AI-driven offensive frameworks | CISA says it has responded to "numerous" incidents in which attackers used AI-backed offensive frameworks against federal civilian agencies, state and local governments and critical infrastructure, and did not give a count. | United States (Canada and Ghana also reported incidents) | Ongoing | [The Record](https://therecord.media/cisa-says-numerous-attacks-on-govs-artex-cairn-aofs) |
| Dec 1–2 (disclosed Dec 4) | Monash IVF | The company reports material unauthorised access to patient health, identity and bank details after a social-engineering attack and a website flaw; the number affected is not yet stated. | Australia | Ongoing | [The Guardian](https://www.theguardian.com/business/2026/dec/04/personal-details-of-up-to-14m-australians-compromised-in-cyber-criminal-hack-on-woolworths) |
| Dec 2 (disclosed Dec 3) | Dan Murphy's (My Dan's membership platform) | Names, contact details and birth dates were accessed for fewer than 0.5% of more than 5.5 million members; no payment details or passwords. | Australia | Resolved (contained) | [ABC News](https://www.abc.net.au/news/2026-12-03/dan-murphys-my-dans-customer-information-data-breach/107459406) |
| Dec 3 | Port of Rotterdam Authority | Employee names, titles, business phone numbers and emails were accessed; shipping operations and customer or supplier data were not affected. | Netherlands | Ongoing (investigating) | [BleepingComputer](https://www.bleepingcomputer.com/news/security/port-of-rotterdam-authority-investigates-data-breach-exposing-employee-info/) |
| Dec 4 | Woolworths customer database | Up to 14 million member records (names, addresses, emails, phones, birth dates, rewards card numbers) may be exposed; no card, bank or password data, no ransom demand yet, and the rewards app is offline. | Australia | Ongoing | [The Guardian](https://www.theguardian.com/business/2026/dec/04/personal-details-of-up-to-14m-australians-compromised-in-cyber-criminal-hack-on-woolworths) |

### Ongoing events

Still open as of Dec 4, 2026, after a same-day status check. Earliest start first. Start dates are as the sources state them.

| Victim | Started | Summary | Status | Location | Source |
|---|---|---|---|---|---|
| Waterbury Public Schools | Nov 25 | Waterbury Public Schools said about 1,500 of 3,500 district accounts were accessed in an attempted ransomware attack, and a forensic firm is determining what was reached. | Core systems restored; forensic investigation continuing (as of Dec 2) | United States, Waterbury, Connecticut | [WSHU](https://www.wshu.org/connecticut-news/2026-12-02/ct-waterbury-schools-will-investigate-cyberattack) |
| UK Department for Work and Pensions (DWP) | Nov 26 | After suspicious activity on Nov 26, the UK Department for Work and Pensions took some online services offline and later confirmed an AI-enabled cyber-attack; Universal Credit is back, but not all services are. | Phased recovery underway; investigation ongoing (updated Dec 4) | United Kingdom | [GOV.UK](https://www.gov.uk/government/news/temporary-disruption-to-some-dwp-online-services) |
| Walmart (unverified claim) | Nov 30 | The Inception extortion group listed Walmart on its leak site, claiming it published 58GB of internal HR, labor-relations, strategy and supply-chain files, with no customer, payment or Sam's Club member data mentioned. | Claimed, unverified; Walmart has not commented (as of Dec 1) | United States, Bentonville, Arkansas | [BreachNews](https://breachnews.com/breaches/walmart-inception-leak-site-claim/) |

## Critical events

| Date | Event | Why it ranks here | Source |
|---|---|---|---|
| Dec 1 | CISA: AI-driven offensive frameworks | The US cyber agency is treating AI-accelerated intrusion tools as an active, widespread threat to federal and critical-infrastructure networks. | [The Record](https://therecord.media/cisa-says-numerous-attacks-on-govs-artex-cairn-aofs) |
| Nov 27 | US Air Force Cloud One breach | A reported control-plane compromise of a platform that hosts command-and-control, personnel and logistics systems. | [CNBC / Reuters](https://www.cnbc.com/2026/11/27/hackers-breach-us-air-force-flagship-cloud-one-computing-platform.html) |
| Dec 1–2 | Global Affairs Canada export-permit theft | About 125,000 documents from the system that manages permits for military, nuclear and chemical goods were taken with AI-enabled tools. | [Canada.ca](https://www.canada.ca/en/global-affairs/news/2026/12/update-on-the-global-affairs-canada-cyber-security-breach.html) |
| Nov 30 | Check Point management servers (GT13 / Rejetto HFS) | Compromised security-management servers can expose firewall policy and credentials for many downstream customers, and CISA added the entry-point flaw to KEV. | [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html) |
| Dec 4 | Woolworths customer database | The week's largest consumer exposure at up to 14 million records, still developing. | [The Guardian](https://www.theguardian.com/business/2026/dec/04/personal-details-of-up-to-14m-australians-compromised-in-cyber-criminal-hack-on-woolworths) |
| Dec 2 | Osaic Wealth breach | SSNs and account numbers for 3.3 million people from a wealth manager, with attackers inside from Nov 1 to Nov 9. | [SecurityWeek](https://www.securityweek.com/osaic-wealth-data-breach-affects-3-3-million-individuals/) |

## Notable ransomware victims

Earliest to latest. Claim-only listings are taken from criminal leak sites and are unverified unless the victim says otherwise.

| Date | Victim | Group | Location | Status | Summary | Source |
|---|---|---|---|---|---|---|
| Nov 27 | Pamtek | Not stated | South Korea | Confirmed | One server was encrypted on Nov 23 and restored from backup; regulators were notified. | [The Elec](https://www.thelec.net/news/articleView.html?idxno=15984) |
| Nov 28 | Thomas More University of Applied Sciences | Qilin | Belgium | Confirmed | Moved from claimed to confirmed after the university acknowledged personal data was stolen. | [Breach News](https://breachnews.com/ransomware/thomas-more-university-qilin-ransomware-leak-site-claim/) |
| Dec 1 | Waterbury Public Schools | Not stated | United States (Connecticut) | Confirmed | The city confirmed a ransomware attack with about 1,500 accounts (about 42%) accessed. | [WFSB](https://www.wfsb.com/2026/12/01/waterbury-leaders-release-more-details-school-district-cybersecurity-incident/) |
| Dec 1 | Musashino University school group | Not stated | Japan | Confirmed | Ransomware data theft affecting 8,242 people, including 6,204 student and child records. | [iPCrime](https://www.ipcrime.com/2026/12/01/musashino-university-school-group-ransomware-notifies-8242-people/) |
| Dec 2 | Foxconn (Hon Hai) | WhiteArmor | Taiwan | Confirmed intrusion; data claim unverified | Listed Nov 29; Foxconn confirmed a server compromise in a regulatory filing, and the group demands $15M by Dec 19. | [The Register](https://www.theregister.com/cyber-crime/2026/12/03/foxconn-confirms-cyberattack-as-extortion-crew-demands-15m/5314238) |
| Dec 2 | LifeStance Health | Redwire | United States | Confirmed exposure (vendor-related) | Redwire mass-emailed patients; LifeStance confirmed a marketing-vendor-related exposure of patient contact data. | [TechCrunch](https://techcrunch.com/2026/12/02/hacking-group-claims-data-breach-at-therapy-platform-lifestance-by-mass-emailing-patients/) |
| Dec 2 | TransUnion | N0n | United States (Illinois) | Claim only | N0n claims marketing data; TransUnion says it belongs to a third party and its systems were not compromised. | [TransUnion](https://newsroom.transunion.com/transunion-statement/) |
| Dec 2 | McLane Company | WhiteArmor | United States | Claim only | WhiteArmor says negotiations stalled and posted a small sample; McLane has made no announcement. | [ransomware.live](https://www.ransomware.live/id/TWNMYW5lQFdoaXRlYXJtb3I) |
| Dec 3 | Accenture | INC | Not stated | Confirmed, limited scope | INC claims 35 GB; Accenture says the incident is confined to one client's service-delivery environment. | [SecurityWeek](https://www.securityweek.com/accenture-responds-to-inc-ransomware-groups-data-theft-claims/) |
| Dec 3 | Liberty Mutual; UChicago Medicine; University of Rochester Medical Center | Redwire | Not stated; United States; United States | Claim only | All three listed on Redwire's leak site; none confirmed. | [ransomware.live](https://api.ransomware.live/v2/recentvictims) |
| Dec 3 | Saia; nvidia.com | Emperador; Incransom | Not stated | Claim only | Both listed on leak sites; earlier NVIDIA reports pointed to a third party. | [ransomware.live](https://api.ransomware.live/v2/recentvictims) |
| Dec 4 | Toyota | Everest | Japan | Claim only | Listed on Everest's leak site; Toyota has not confirmed and no details of data or systems are public. | [ransomware.live](https://www.ransomware.live/id/VG95b3RhQGV2ZXJlc3Q) |
| Dec 4 | Bazaarvoice | N0n | United States | Claim only | Listed on N0n's leak site; no company statement found. | [ransomware.live](https://www.ransomware.live/recent) |

## New actively exploited vulnerabilities

### Added to the CISA KEV catalog, Nov 27 – Dec 4

| Date added | CVE | Vendor / product | Federal due date | Summary | Source |
|---|---|---|---|---|---|
| Dec 3 | CVE-2026-87887 | Acronis Backup (cPanel/WHM and Plesk) | Dec 17 | Incorrect-authorization flaw under active exploitation; fixed in cPanel/WHM build 1.9.3.1031 and Plesk build 1.8.12-659. | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/03/cisa-adds-one-known-exploited-vulnerability-catalog) |
| Nov 30 | CVE-2026-125160 | TYPO3 CMS | Dec 14 | Information disclosure that reveals upload paths and can enable cross-site scripting; TYPO3 said it was known to be exploited on Nov 17. | [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html) |
| Nov 30 | CVE-2026-61500 | Rejetto HTTP File Server (HFS) | Dec 3 (passed) | Weak random-number flaw lets an unauthenticated attacker forge an admin cookie and run code; used in the Check Point campaign. | [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html) |
| Nov 27 | CVE-2026-120705 | OSGeo GeoServer | Nov 30 (passed) | XML injection vulnerability added on evidence of active exploitation. | [CISA](https://www.cisa.gov/news-events/alerts/2026/11/27/cisa-adds-three-known-exploited-vulnerabilities-catalog) |
| Nov 27 | CVE-2026-129243 | OSGeo GeoServer | Nov 30 (passed) | Incorrect-authorization vulnerability added on evidence of active exploitation. | [CISA](https://www.cisa.gov/news-events/alerts/2026/11/27/cisa-adds-three-known-exploited-vulnerabilities-catalog) |
| Nov 27 | CVE-2026-136716 | Drupal Core | Nov 30 (passed) | Improper check for unusual or exceptional conditions, added on evidence of active exploitation. | [CISA](https://www.cisa.gov/news-events/alerts/2026/11/27/cisa-adds-three-known-exploited-vulnerabilities-catalog) |

### Exploited this week but not newly added to KEV

| CVE | Vendor / product | KEV status | Summary | Source |
|---|---|---|---|---|
| CVE-2026-125812 | WP Rocket (WordPress plugin) | Not in KEV | Unauthenticated remote code execution, CVSS 9.8; Patchstack saw exploitation from Nov 25 and automated campaigns from Nov 26; fixed in 3.24.2. | [Patchstack](https://patchstack.com/articles/critical-wp-rocket-rce-cve-2026-125812-under-active-attack/) |
| CVE-2026-123890 | Broadcom VMware vCenter | KEV Nov 20, due Nov 23 | Authentication bypass used as a zero-day by a suspected China-linked group since September; patched Nov 19 in VMSA-2026-0009. | [BleepingComputer](https://www.bleepingcomputer.com/news/security/vmware-patches-vcenter-zero-day-exploited-in-attacks-since-september/) |
| CVE-2026-0257 | Palo Alto Networks PAN-OS GlobalProtect | KEV May 13 | Authentication bypass; Unit 42's latest update (Oct 19–20) reports use by Qilin and INC. I found no newer exploitation report dated in this window. | [Unit 42](https://unit42.paloaltonetworks.com/active-exploitation-of-pan-os-cve-2026-0257/) |

## Affected companies watchlist

| Company or provider | Incident type | Why it is on the list | Location | Source |
|---|---|---|---|---|
| Accenture | Ransomware, supply-chain compromise | INC claims data from a client delivery environment; Accenture has not named the client. | Not stated | [SecurityWeek](https://www.securityweek.com/accenture-responds-to-inc-ransomware-groups-data-theft-claims/) |
| Australian consumer brands | Breach, outage, vulnerability exposure | Woolworths, Dan Murphy's, DoorDash and Monash IVF were all reported in the same 48 hours. | Australia | [The Guardian](https://www.theguardian.com/business/2026/dec/04/personal-details-of-up-to-14m-australians-compromised-in-cyber-criminal-hack-on-woolworths) |
| Canadian organizations | Breach, outage | Global Affairs Canada, Pacific Blue Cross and easyDNS each reported incidents in the window. | Canada | [Canada.ca](https://www.canada.ca/en/global-affairs/news/2026/12/update-on-the-global-affairs-canada-cyber-security-breach.html) |
| Check Point and Rejetto HFS users | Breach, vulnerability exposure, supply-chain compromise | 24 Check Point Security Management servers were reached in the GT13 campaign, with a Rejetto HFS server used as the relay. | Global | [SecurityWeek](https://www.securityweek.com/check-point-security-management-servers-hacked-in-ai-assisted-campaign/) |
| Cleo (EDI / managed file transfer) | Outage | Cleo's status page shows an outage affecting all customers using SFTP (CIC Engine and Protocol Engine), starting Dec 2 at 5:00 PM CST and posted retroactively Dec 3 at 10:41 AM CST as already resolved, with no components listed and impact "none". Cleo promises a root-cause report within five business days. EDI trading partners should check for missed SFTP transmissions that evening. | Not stated | [Cleo status](https://status.cleo.com/api/v2/incidents.json) |
| CrowdStrike, Zscaler, Akamai, Cloudflare, OpenText | Outage (Zscaler only) | No security incident or advisory affecting customers found in the window; Zscaler resolved a DLP scanning outage on Dec 3. | Global | [Zscaler Trust](https://trust.zscaler.com/zscloud.net/posts/33016) |
| Fortinet | Vulnerability exposure | FortiMail OS command injection CVE-2026-126158 (FG-IR-26-210) affects 8.0.0–8.0.1, needs administrator access, is fixed in 8.0.2 and is not known to be exploited. | Global | [Fortinet PSIRT](https://fortiguard.fortinet.com/psirt/FG-IR-26-210) |
| Foxconn (Hon Hai) | Ransomware | Second confirmed intrusion this year (the first, in May, was claimed by Nitrogen) and a supplier hub for Apple, Nvidia and Dell. WhiteArmor also claimed Maersk in November and McLane this week. | Taiwan | [The Register](https://www.theregister.com/cyber-crime/2026/12/03/foxconn-confirms-cyberattack-as-extortion-crew-demands-15m/5314238) |
| GitHub (availability, not an attack) | Outage | A critical Actions and webhooks incident ran Dec 2 from 10:26 AM to 2:51 PM CST, and a further critical disruption ran Dec 3 from 5:29 to 5:57 AM CST. | Global | [GitHub Status](https://stspg.io/1vhl5mtky7g3) |
| Microsoft Entra ID customers | Phishing | 305 organizations hit by device-code phishing that plants rogue devices. | Global | [BleepingComputer](https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants/) |
| Oracle OCI US East, Ashburn (availability, not an attack) | Outage | A datacenter power outage began Dec 1 at 3:31 PM CST and was resolved Dec 2 at 3:06 PM CST; dependent services such as NetSuite and Kinsta were affected. | United States (Virginia) | [Outage Deck](https://outagedeck.com/incidents/oracle-cloud-multiple-services-us-east-ashburn-fd17d8bc-2026-12-03) |
| Palo Alto Networks | Vulnerability exposure | Two separate items: ransomware crews using CVE-2026-0257 against GlobalProtect (Unit 42), and critical NGINX HTTP/2 flaws in PAN-OS and Panorama with hotfixes out and no exploitation known to the vendor. | Global | [PAN advisory](https://security.paloaltonetworks.com/CVE-2026-123633) |

## Key threat actor activity

Named victims or incidents from Nov 27 to Dec 4 in sources already used for this report, not a complete global total. Uncounted rows are last, then by most recent activity.

| Actor or campaign | Activity, Nov 27–Dec 4 | Dates | Summary | Source |
|---|---|---|---|---|
| INC and Qilin | 19 victims (14 Qilin, 5 INC/IncRansom; digests, report, ransomware.live) | Dec 1–3; exploitation reported Oct 19 | INC listed Accenture; Unit 42 reports both groups using PAN-OS CVE-2026-0257 for initial access, then moving to the VMware layer. | [Unit 42](https://unit42.paloaltonetworks.com/active-exploitation-of-pan-os-cve-2026-0257/) |
| Everest and N0n | 7 victims (5 N0n, 2 Everest; digests, report, ransomware.live) | Dec 2–4 | Everest listed Toyota; N0n listed TransUnion and Bazaarvoice, all claims only. | [ransomware.live](https://www.ransomware.live/recent) |
| Redwire | 4 victims (report + digests) | Dec 1–3 | Mass-emailed LifeStance patients and listed Liberty Mutual and two US medical centers. | [TechCrunch](https://techcrunch.com/2026/12/02/hacking-group-claims-data-breach-at-therapy-platform-lifestance-by-mass-emailing-patients/) |
| WhiteArmor | 2 victims (report + digests) | Nov 29 – Dec 2 | New extortion group (first named victims in October) behind Foxconn, a Nov 7 Maersk claim and a McLane claim. | [The Register](https://www.theregister.com/cyber-crime/2026/12/03/foxconn-confirms-cyberattack-as-extortion-crew-demands-15m/5314238) |
| AI-enabled offensive frameworks (Artex, Cairn, PentAGI, HexStrike, CyberStrikeAI) | Not counted (CISA did not give a count) | Dec 1 | CISA's advisory says these tools raise the speed and scale of intrusions; Microsoft says China state-backed groups now use Artex, and Canadian officials saw privileged cloud access within three hours of target selection. | [The Record](https://therecord.media/cisa-says-numerous-attacks-on-govs-artex-cairn-aofs) |
| Device-code phishing operator (unattributed) | Not counted (Huntress totals cover all of November, not only this window) | November; reported Dec 3 | Registered 468 rogue Windows devices across 305 Entra tenants, apparently using ROADtools defaults, to steal data from OneDrive, SharePoint and Exchange. | [BleepingComputer](https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants/) |
| GT13 (GreyNoise designation) | Not counted (attributed intrusions were Oct 2–Nov 2) | Oct 2 – Nov 2; KEV Nov 30 | Used an AI-enabled pipeline and a hijacked Rejetto HFS server to attack Check Point management servers at 22 or more organizations. | [SecurityWeek](https://www.securityweek.com/check-point-security-management-servers-hacked-in-ai-assisted-campaign/) |
| Armory Castle (formerly UNC5221), suspected China-linked | Not counted (reported Nov 19, before this window) | Sept – Nov 19 | Chained a BeyondTrust zero-day into a VMware vCenter zero-day (CVE-2026-123890); reported Nov 19, just before the window, and still relevant to unpatched estates. | [BleepingComputer](https://www.bleepingcomputer.com/news/security/vmware-patches-vcenter-zero-day-exploited-in-attacks-since-september/) |

## Recommended actions

1. Patch or retire exposed KEV items now: Acronis Backup for cPanel/WHM (build 1.9.3.1031) and Plesk (1.8.12-659) by Dec 17, TYPO3 by Dec 14, and confirm Rejetto HFS, GeoServer and Drupal were handled by their Nov 30 and Dec 3 deadlines.
2. Check VMware vCenter against VMSA-2026-0009 (CVE-2026-123890) and, if any estate was unpatched since September, hunt for administrator sessions and new SSO accounts.
3. Block Entra device-code authentication through Conditional Access where it is not needed, then search for rogue devices named with the MH- prefix; remove devices first, then revoke sessions and reset credentials.
4. Palo Alto Networks: for GlobalProtect, use a dedicated authentication-override certificate or disable the option (CVE-2026-0257); for management planes, check whether HTTP/2 is enabled and apply the hotfixes for the NGINX flaws.
5. Ask for exposure confirmations from vendors tied to this week's incidents: Foxconn and its suppliers (WhiteArmor deadline Dec 19), Accenture client engagements, and any easyDNS or Check Point management dependencies, including rotating AWS keys stored with easyDNS.
6. EDI and file transfer: confirm with trading partners that no SFTP transmissions were lost on the evening of Dec 2, and collect Cleo's root-cause report, due about Dec 10.
7. Update any WordPress property running WP Rocket to 3.24.2 or later, or turn off the two affected features until it is updated.
8. Review the speed of your own patch and detection cycle against CISA's guidance on AI-driven offensive frameworks, since the advisory describes intrusions at a pace that shortens the usual patching window.
9. Prepare staff and customers for phishing that uses the exposed contact data from Woolworths, Dan Murphy's, DoorDash, Osaic and Octopus.

## Sources and limits

- Verified live this session: the CISA KEV catalog (released Dec 3), CISA alert pages for Nov 27 and Dec 3, Cleo and GitHub status APIs, ransomware.live recent victims, and the linked articles from BleepingComputer, SecurityWeek, The Record, The Register, CNBC, The Guardian and Unit 42.
- Carried from the noon digests and not re-opened: Waterbury, Musashino, Pamtek, Thomas More, LifeStance, CHU de Bordeaux, Port of Rotterdam, the McLane and TransUnion claims, and the Oracle OCI Ashburn timing (the OCI status API was not readable).
- No Dec 4 noon digest existed yet, so incidents after about 8:40 AM CST on Dec 4 are not included. Toyota is a claim only.
- Left out because only one weak source was found: the Manchester Airports Group report and the Ghana banking disruption.
- No CrowdStrike advisory and no OpenText incident were found in the window; the OpenText result rests on the Dec 3 digest check.
