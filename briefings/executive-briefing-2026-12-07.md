# Executive cyber briefing: Nov 30 – Dec 7, 2026

Generated Dec 7, 2026, CST.

Prepared for John Barbagallo. An unpatched Exchange zero-day, a week-long outage at Des Moines-based Principal Financial Group and a global production halt at LG Energy Solution defined the week; times are Central (CST).

## Executive summary

Microsoft warned on Dec 6 that attackers are exploiting an unpatched cross-site scripting flaw in Outlook Web Access on on-premises Exchange Server (CVE-2026-145693). No permanent fix exists yet, only a temporary mitigation. CISA's Dec 4 KEV additions for Azure API Management and Ping Identity PingIDM carry a federal deadline of today, Dec 7, and attackers began trying the JetBrains TeamCity build-agent bypass one day after it was disclosed.

Principal Financial Group, which is headquartered in Des Moines, took all of its systems offline after it found suspicious activity late on Dec 2. Its website, portals, app and call centers were down for several days. It reports no customer-data impact, and some services were still delayed as of Dec 6. LG Energy Solution halted battery production worldwide after a cyberattack on Dec 6, and 7 of its 15 plants, all in the US, had restarted by Dec 7. Woolworths' breach escalated on Dec 7 when data on 10.3 million customers was advertised for sale. NRG Energy, Liberty Mutual (through a vendor), Mixpanel, Interac and Manulife Hong Kong also disclosed breaches.

The FBI (Dec 5) followed CISA (Dec 1) in warning that autonomous AI attack frameworks are being used against government and critical infrastructure. The extortion group Redwire kept emailing victims' customers directly, and Emperador posted unverified claims against Nestlé and Estes Express Lines.

> **What needs a decision this week:** Confirm that on-premises Exchange servers have the CVE-2026-145693 mitigation applied, and that Azure API Management, PingIDM, TeamCity, Veeam Service Provider Console and Acronis Backup are patched or not in use. Also confirm whether any retirement, benefits or vendor relationship depends on Principal Financial Group.

## Major cyber incidents overview

Earliest to latest. Ongoing means still under investigation or still affecting service; resolved means contained.

| Date | Incident | Summary | Location | Status | Source |
|---|---|---|---|---|---|
| Nov 30 | Pacific Blue Cross | This health-benefits provider has about 1.7 million members. It contained the incident and dental and pharmacy direct billing are back, but other claims processing is delayed and data access is still under investigation. | Canada (British Columbia) | Ongoing (as of Dec 4) | [BleepingComputer](https://www.bleepingcomputer.com/news/security/insurance-provider-pacific-blue-cross-investigates-cyberattack/) |
| Dec 1 | CISA advisory on AI-driven offensive frameworks | CISA says it has responded to "numerous" incidents in which AI-backed offensive frameworks were used against federal, state and local, and critical-infrastructure targets. It gave no count. | United States | Ongoing | [The Record](https://therecord.media/cisa-says-numerous-attacks-on-govs-artex-cairn-aofs) |
| Nov 25 (disclosed Dec 1–2) | Global Affairs Canada, export-permit system (NEXCOL) | An AI-enabled attack took about 125,000 documents affecting roughly 4,600 people and organizations. The government says it is contained. | Canada | Resolved (contained) | [Canada.ca](https://www.canada.ca/en/global-affairs/news/2026/12/update-on-the-global-affairs-canada-cyber-security-breach.html) |
| Nov 1–9 (disclosed Dec 2) | Osaic Wealth | Attackers exposed the names, SSNs and account numbers of 3,336,120 people. The company says its systems are secured. | United States | Resolved (contained) | [SecurityWeek](https://www.securityweek.com/osaic-wealth-data-breach-affects-3-3-million-individuals/) |
| Dec 2 | Foxconn (Hon Hai) | Foxconn confirmed an intrusion into some IT systems after WhiteArmor demanded $15 million by Dec 19. Operations are reported as normal. | Taiwan | Ongoing | [The Register](https://www.theregister.com/cyber-crime/2026/12/03/foxconn-confirms-cyberattack-as-extortion-crew-demands-15m/5314238) |
| Dec 2 (disclosed Dec 3) | Dan Murphy's (My Dan's membership platform) | Names, contact details and birth dates were accessed for fewer than 0.5% of more than 5.5 million members. No payment details or passwords were taken. | Australia | Resolved (contained) | [ABC News](https://www.abc.net.au/news/2026-12-03/dan-murphys-my-dans-customer-information-data-breach/107459406) |
| Dec 2 (confirmed Dec 6) | Principal Financial Group | After finding suspicious activity late on Dec 2, Principal took all of its systems offline, including the website, portals, app and call centers. It says the activity is contained and it has found no impact to customer data or accounts. | United States (Des Moines, Iowa) | Ongoing (restoration underway, some services delayed as of Dec 6) | [BleepingComputer](https://www.bleepingcomputer.com/news/security/principal-financial-group-cyberattack-forces-systems-offline/), [KCCI](https://www.kcci.com/article/principal-financial-reports-technology-disruption-in-des-moines/74624871) |
| Dec 2–3 | Texas Commission on Environmental Quality (TCEQ) | The agency's website and phones went down on Dec 2, and it confirmed a cyberattack on Dec 3. Texas Cyber Command is responding and has not said whether ransomware is involved. | United States (Texas) | Ongoing | [The Record](https://therecord.media/texas-cyberattack-environmental-outage) |
| Oct 22 – Nov 25 (disclosed Dec 3) | DoorDash | Attackers used automated AI tools to exploit a vulnerability and reached mostly contact data. No passwords or payment data were taken, and the flaw has been patched. | Not stated | Resolved (contained) | [BleepingComputer](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/) |
| November (reported Dec 3) | Device-code phishing against Microsoft Entra | Huntress counted 468 rogue device registrations across 305 organizations. The devices keep access after a password reset until they are removed. | Global | Ongoing | [BleepingComputer](https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants/) |
| Dec 3 | Port of Rotterdam Authority | Employee names, titles and business contact details were accessed. Shipping operations were not affected. | Netherlands | Ongoing (investigating) | [BleepingComputer](https://www.bleepingcomputer.com/news/security/port-of-rotterdam-authority-investigates-data-breach-exposing-employee-info/) |
| Dec 4 (data for sale Dec 7) | Woolworths customer database | Attackers accessed member records with names, addresses, birth dates and Everyday Rewards numbers. On Dec 7 the ABC found data on 10.3 million customers advertised for sale on the dark web, and Woolworths now says 14 million is the database's record count, not the number of people affected. | Australia | Ongoing | [ABC News](https://www.abc.net.au/news/2026-12-07/woolworths-hack-customer-data-on-dark-web/107468870) |
| Dec 4 | G.SKILL website | Download links on gskill.com were changed to point to a lookalike domain serving a Windows backdoor. | Not stated | Not stated | [BleepingComputer](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/) |
| Dec 4 | Sonnen-Gesundheitszentrum medical network | Bavarian prosecutors confirmed a ransomware attack with extortion attempts affecting data on up to 225,000 patients across 41 practices. The Gentlemen claimed it on Nov 25. | Germany (Munich, Bavaria) | Ongoing | [DataBreaches.net](https://databreaches.net/2026/12/06/medical-practice-network-hit-by-ransomware-data-of-up-to-225000-patients-affected/) |
| Dec 4 (reported Dec 7) | NRG Energy | An SEC filing says a third party obtained the names, addresses and birth dates of a limited number of current and prospective customers. Power plants and financial data were not affected. | United States and Canada | Ongoing (scope being assessed) | [BleepingComputer](https://www.bleepingcomputer.com/news/security/nrg-energy-discloses-data-breach-exposing-customer-information/) |
| Dec 4–6 | Liberty Mutual (third-party vendor) | Redwire emailed customers claiming 165,000 records and 257,000 home-scan photos (47 GB). Liberty Mutual is investigating a breach at a vendor. | United States | Ongoing (investigating; claim volume unverified) | [BleepingComputer](https://www.bleepingcomputer.com/news/security/liberty-mutual-investigates-data-breach-after-hackers-email-customers/) |
| Dec 5 | FBI warning on autonomous AI attack frameworks | The FBI warned that tools such as ARTEX have been used against government, law-enforcement and critical-infrastructure targets since at least October. It named no victims and gave no count. | Global | Ongoing | [The Hacker News](https://thehackernews.com/2026/12/fbi-warns-hackers-are-using-autonomous.html) |
| Dec 5 | Mixpanel | Attackers exploited a flaw in third-party open-source software to reach a subset of customers. Mixpanel patched the flaw, signed out all users, rotated credentials and disabled API-secret authentication. It has not said what data was exposed. | Not stated | Contained; scope not disclosed | [BleepingComputer](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/) |
| Dec 5 | Mooney S.p.A. | The payments company confirmed a cyberattack and extortion attempts and says it paid no ransom. h4x0r LAaB claims about 66 GB and posted samples with tax codes and IBANs. | Italy (Milan) | Confirmed; data claim unverified | [Pasquale Pillitteri](https://pasqualepillitteri.it/en/news/39743/mooney-confirms-cyberattack-no-ransom-paid) |
| Dec 6 | Monash IVF | The company confirmed that patient health and fertility-treatment data was stolen after a website flaw and a social-engineering attack, found on Dec 1–2. | Australia | Ongoing | [BleepingComputer](https://www.bleepingcomputer.com/news/security/monash-ivf-data-breach-exposes-fertility-patient-data/) |
| Dec 6 | Interac | Interac says an AI-assisted attack exposed personal or sensitive information of fewer than 8,000 people. | Canada | Confirmed | [Global News Canada](https://newsglobalcanada.com/2026/12/06/ai-assisted-cyberattack-exposed-personal-or-sensitive-information-interac-says/) |
| Dec 6 | Manulife (Hong Kong) | Hong Kong's privacy commissioner says unauthorized access may expose data on about 68,667 clients and 6,578 agents. | Hong Kong | Ongoing (investigating) | [The Standard](https://www.thestandard.com.hk/news/article/350606/PCPD-says-Manulife-info-security-incident-may-expose-74000-clients-and-agents-data) |
| Dec 6 | LG Energy Solution | A cyberattack detected early Dec 6 forced the company to shut its networks and halt production worldwide. By Dec 7, 7 of its 15 plants, all in the US, had restarted. Korean media report suspected ransomware, which the company has not confirmed. | South Korea (plants worldwide) | Ongoing (phased restart) | [The Record](https://therecord.media/lg-energy-cyberattack-factories) |
| Dec 6 | Microsoft Exchange OWA zero-day | Microsoft says attackers are exploiting CVE-2026-145693, an XSS flaw triggered by a crafted email in on-premises Exchange Server Subscription Edition. No patch exists yet, only a re-enabled mitigation. | Global | Ongoing (no patch) | [The Hacker News](https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html) |

### Ongoing events

These incidents started on or after Nov 23, are still open as of Dec 7, 2026, and are not in the table above. Earliest start first. Start dates are as the sources state them.

| Victim | Started | Summary | Status | Location | Source |
|---|---|---|---|---|---|
| American Bar Association | Nov 24 | The ABA website has been down since Nov 24 because of what the ABA calls "AI-powered malicious activity." A breach and extortion demand reported by a single source are unverified. | Website still offline; no return date (as of Dec 4) | United States | [The Record](https://therecord.media/american-bar-extended-website-outage-ai-attacks) |
| Waterbury Public Schools | Nov 25 | About 1,500 of 3,500 district accounts were accessed in an attempted ransomware attack. | Core systems restored; forensic investigation continuing (as of Dec 2) | United States (Waterbury, Connecticut) | [WSHU](https://www.wshu.org/connecticut-news/2026-12-02/ct-waterbury-schools-will-investigate-cyberattack) |
| UK Department for Work and Pensions (DWP) | Nov 26 | After an AI-enabled attack, Universal Credit returned on Dec 2 and State Pension and Child Maintenance on Dec 4. DWP found no evidence that customer data or passwords were accessed, but back-end credentials were. | Phased recovery; access may be intermittent (as of Dec 7) | United Kingdom | [PublicTechnology](https://www.publictechnology.net/2026/12/07/society-and-welfare/dwp-launches-careful-and-phased-cyberattack-recovery-as-services-come-back-online/) |
| US Air Force Cloud One | Nov 27 | Reuters sources say hackers reached the control plane of the Air Force's cloud platform. Migrations are paused, and the attacker and any data theft are unknown. | Under investigation (as of Dec 4) | United States | [DefenseScoop](https://defensescoop.com/2026/12/04/cyber-experts-call-for-accountability-following-cloud-one-breach/) |
| Octopus Cards | Nov 27 | About 600,000 payee records and about 700 identity-document copies were accessed. Octopus has found no customer financial loss. | Investigating (as of Dec 2) | Hong Kong | [Octopus press release](https://www.octopus.com.hk/en/corporate/media/press-releases/2026/20261202.html) |
| Walmart (unverified claim) | Nov 30 | The Inception group claims it published 58 GB of internal HR, strategy and supply-chain files. | Claimed, unverified; no Walmart comment (as of Dec 1) | United States (Bentonville, Arkansas) | [BreachNews](https://breachnews.com/breaches/walmart-inception-leak-site-claim/) |

## Critical events

| Date | Event | Why it ranks here | Source |
|---|---|---|---|
| Dec 6 | Exchange OWA zero-day CVE-2026-145693 | It is exploited, unpatched and delivered by email to any on-premises Exchange Server Subscription Edition. Exchange 2016 and 2019 will not get a fix. | [Microsoft Exchange blog](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588) |
| Dec 2–6 | Principal Financial Group outage | A major Iowa retirement and insurance provider serving about 83 million customers was fully offline for several days. | [BleepingComputer](https://www.bleepingcomputer.com/news/security/principal-financial-group-cyberattack-forces-systems-offline/) |
| Dec 6 | LG Energy Solution production halt | A global EV-battery supplier stopped all factories, which creates supply-chain risk for automakers. | [The Record](https://therecord.media/lg-energy-cyberattack-factories) |
| Dec 1 and Dec 5 | CISA and FBI on autonomous AI attack frameworks | Two federal agencies now say AI-driven intrusion tooling is in active use against government and critical infrastructure. | [The Hacker News](https://thehackernews.com/2026/12/fbi-warns-hackers-are-using-autonomous.html) |
| Dec 7 | Woolworths data offered for sale | Data on 10.3 million customers is on the market, which raises the phishing and scam risk. | [ABC News](https://www.abc.net.au/news/2026-12-07/woolworths-hack-customer-data-on-dark-web/107468870) |
| Dec 4 | CISA KEV: Azure API Management and PingIDM | Exploited flaws in a cloud API gateway and an identity platform, with a federal deadline of Dec 7. | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog) |

## Notable ransomware victims

Earliest to latest. Listings that come only from criminal leak sites are unverified unless the victim says otherwise.

| Date | Victim | Group | Location | Status | Summary | Source |
|---|---|---|---|---|---|---|
| Dec 1 | Waterbury Public Schools | Not stated | United States (Connecticut) | Confirmed | The city confirmed a ransomware attack in which about 1,500 accounts were accessed. | [WFSB](https://www.wfsb.com/2026/12/01/waterbury-leaders-release-more-details-school-district-cybersecurity-incident/) |
| Dec 1 | Musashino University school group | Not stated | Japan | Confirmed | Ransomware data theft affected 8,242 people. | [iPCrime](https://www.ipcrime.com/2026/12/01/musashino-university-school-group-ransomware-notifies-8242-people/) |
| Dec 2 | Foxconn (Hon Hai) | WhiteArmor | Taiwan | Intrusion confirmed; data claim unverified | WhiteArmor demands $15 million by Dec 19. | [The Register](https://www.theregister.com/cyber-crime/2026/12/03/foxconn-confirms-cyberattack-as-extortion-crew-demands-15m/5314238) |
| Dec 2 | LifeStance Health | Redwire | United States | Exposure confirmed (vendor-related) | Redwire mass-emailed patients, and LifeStance confirmed that patient contact data was exposed through a marketing vendor. | [TechCrunch](https://techcrunch.com/2026/12/02/hacking-group-claims-data-breach-at-therapy-platform-lifestance-by-mass-emailing-patients/) |
| Dec 2 | TransUnion | N0n | United States (Illinois) | Claim only | TransUnion says the data belongs to a third party and its own systems were not compromised. | [TransUnion](https://newsroom.transunion.com/transunion-statement/) |
| Dec 2 | McLane Company | WhiteArmor | United States | Claim only | WhiteArmor posted a sample, and McLane has made no announcement. | [ransomware.live](https://www.ransomware.live/id/TWNMYW5lQFdoaXRlYXJtb3I) |
| Dec 3 | Accenture | INC | Not stated | Confirmed, limited scope | INC claims 35 GB, and Accenture says the incident is confined to one client's environment. | [SecurityWeek](https://www.securityweek.com/accenture-responds-to-inc-ransomware-groups-data-theft-claims/) |
| Dec 3 | Saia; nvidia.com | Emperador; INC | Not stated | Claim only | Both were listed on leak sites and neither has confirmed. | [ransomware.live](https://api.ransomware.live/v2/recentvictims) |
| Dec 3 | UChicago Medicine; University of Rochester Medical Center | Redwire | United States | Claim only | Both were listed on Redwire's leak site and neither has confirmed. | [ransomware.live](https://api.ransomware.live/v2/recentvictims) |
| Dec 4 | Toyota | Everest | Japan | Claim only | Toyota was listed on Everest's leak site and has not confirmed. | [ransomware.live](https://www.ransomware.live/id/VG95b3RhQGV2ZXJlc3Q) |
| Dec 4 | Bazaarvoice | N0n | United States | Claim only | Bazaarvoice was listed on N0n's leak site, and no company statement was found. | [ransomware.live](https://www.ransomware.live/recent) |
| Dec 4 | Sonnen-Gesundheitszentrum | The Gentlemen (claimed Nov 25) | Germany (Munich, Bavaria) | Confirmed by prosecutors | Data on up to 225,000 patients was affected, with extortion attempts. | [DataBreaches.net](https://databreaches.net/2026/12/06/medical-practice-network-hit-by-ransomware-data-of-up-to-225000-patients-affected/) |
| Dec 4 | Jasper County REMC; Consolidated Electrical Distributors | Play; Takahashi | United States | Claim only | An electric cooperative and an electrical distributor were listed on leak sites. | [ransomware.live](https://www.ransomware.live/recent) |
| Dec 4 | Fraser Yachts, Burgess Yachts, Pantaenius Yacht Insurance and others | h4x0r LAaB | United Kingdom, Germany, France | Claim only | A cluster of yachting and marine-insurance firms was listed on Dec 4–5. | [ransomware.live](https://www.ransomware.live/recent) |
| Dec 4 | About 40 unnamed companies | N0n | Mostly United Kingdom | Claim only | Bulk listings were posted without company names. | [ransomware.live](https://www.ransomware.live/recent) |
| Dec 4–6 | Liberty Mutual | Redwire | United States | Vendor breach under investigation | The status has changed from claim only: Redwire emailed customers, and Liberty Mutual is investigating a third-party vendor. | [BleepingComputer](https://www.bleepingcomputer.com/news/security/liberty-mutual-investigates-data-breach-after-hackers-email-customers/) |
| Dec 5 | Ochsner Health | Redwire | United States | Claim only | The claim covers about 95,000 patient records and 84,000 care-program records, with a Dec 7 deadline. Ochsner has not confirmed. | [BreachNews](https://breachnews.com/breaches/mount-sinai-health-system-redwire-data-leak-claim/) |
| Dec 5 | Graphic Packaging International | Takahashi | United States | Claim only | Graphic Packaging was listed on the leak site, and no company statement was found. | [ransomware.live](https://www.ransomware.live/recent) |
| Dec 5 | Turkish Airlines Business Class Services | SoulGroup | Turkey | Claim only | It was listed on the leak site, and there is no airline statement. | [ransomware.live](https://www.ransomware.live/recent) |
| Dec 5 | Enteracloud; NCM Engineering; Leware Construction; Mudajaya Group | Qilin; Qilin; Akira; Lamashtu | United States; United Kingdom; United States; Malaysia | Claim only | These companies were listed on leak sites. | [ransomware.live](https://www.ransomware.live/recent) |
| Dec 5 | Mooney S.p.A. | h4x0r LAaB | Italy (Milan) | Attack confirmed; data claim unverified | Mooney says it paid no ransom, and the group posted samples. | [Pasquale Pillitteri](https://pasqualepillitteri.it/en/news/39743/mooney-confirms-cyberattack-no-ransom-paid) |
| Dec 6 | Estes Express Lines | Emperador | United States | Claim only | Emperador claims 53.7 MB of driver, customer and facility data and demands $100,000. Estes has disclosed only a connectivity outage. | [Skylance](https://skylancesecurity.com/briefings/global-2026-12-06-estes-express-ransomware) |
| Dec 6 | Mount Sinai Health System | Redwire | United States (New York) | Claim only | Redwire claims about 2.4 million research and survey records, with a Dec 8 deadline. Mount Sinai has not confirmed. | [BreachNews](https://breachnews.com/breaches/mount-sinai-health-system-redwire-data-leak-claim/) |
| Dec 6 | Nestlé | Emperador | Switzerland | Claim only | Emperador claims Azure AD, employee, payment and SAP data and demands $80 million. Nestlé has not confirmed. | [ransomware.live](https://www.ransomware.live/id/TmVzdGxlQGVtcGVyYWRvcg) |
| Dec 6 | Spine Institute of Central Florida and 8 other firms | Qilin | Mostly United States | Claim only | Nine organizations, mostly law firms and small businesses, were listed in one day. | [ransomware.live](https://www.ransomware.live/recent) |
| Dec 6 | Estia Health; Kotak | 2027 Dataleaks; MedusaLocker | Australia; India | Claim only | Both were listed on leak sites and neither has confirmed. | [ransomware.live](https://www.ransomware.live/recent) |
| Dec 6 | LG Energy Solution | Not stated | South Korea | Suspected ransomware, unconfirmed | Korean media report suspected ransomware, and the company has not confirmed it or named an attacker. | [The Record](https://therecord.media/lg-energy-cyberattack-factories) |
| Dec 7 | Lauderdale County; ShipMonk | SoulGroup; Emperador | United States | Claim only | A county government and a fulfillment company were listed on leak sites. | [ransomware.live](https://www.ransomware.live/recent) |

## New actively exploited vulnerabilities

### Added to the CISA KEV catalog, Nov 30 – Dec 7

The catalog was last released Dec 4 (1,814 entries). There were no additions on Dec 5–7.

| Date added | CVE | Vendor / product | Federal due date | Summary | Source |
|---|---|---|---|---|---|
| Dec 4 | CVE-2026-139934 | Microsoft Azure API Management | Dec 7 (today) | Incorrect-authorization vulnerability under active exploitation. | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog) |
| Dec 4 | CVE-2026-80325 | Ping Identity PingIDM | Dec 7 (today) | CVSS 9.3. An authenticated user can run arbitrary scripts on the IDM server through policy object validation. | [The Hacker News](https://thehackernews.com/2026/12/cisa-warns-of-3-critical-pingidm-and.html) |
| Dec 4 | CVE-2026-80326 | Ping Identity PingIDM | Dec 7 (today) | CVSS 9.3. A lower-privileged user can bypass field-level access controls and escalate privileges. | [The Hacker News](https://thehackernews.com/2026/12/cisa-warns-of-3-critical-pingidm-and.html) |
| Dec 3 | CVE-2026-87887 | Acronis Backup (cPanel/WHM and Plesk) | Dec 17 | Incorrect-authorization flaw. It is fixed in cPanel/WHM build 1.9.3.1031 and Plesk build 1.8.12-659. | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/03/cisa-adds-one-known-exploited-vulnerability-catalog) |
| Nov 30 | CVE-2026-125160 | TYPO3 CMS | Dec 14 | Information disclosure that can enable cross-site scripting. | [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html) |
| Nov 30 | CVE-2026-61500 | Rejetto HTTP File Server (HFS) | Dec 3 (passed) | Weak random numbers let attackers forge an admin cookie and run code. It was used in the Check Point campaign. | [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html) |

### Exploited this week but not newly added to KEV

| CVE | Vendor / product | KEV status | Summary | Source |
|---|---|---|---|---|
| CVE-2026-145693 | Microsoft Exchange Server (OWA, on-premises Subscription Edition) | Not in KEV (as of the Dec 4 release) | CVSS 9.3 XSS zero-day triggered by a crafted email, with no patch. The fix is the mitigation used for CVE-2026-42897 (EM Service or EOMT). Exchange Online is not affected. | [Microsoft Exchange blog](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588) |
| CVE-2026-136858 | JetBrains TeamCity On-Premises | Not in KEV | CVSS 9.1 build-agent impersonation. watchTowr saw exploitation attempts one day after the Dec 2 disclosure. It is fixed in 2026.1.7, 2026.2.3 and 2026.3. | [SecurityWeek](https://www.securityweek.com/jetbrains-teamcity-vulnerability-exploited-one-day-after-disclosure/) |
| CVE-2026-58072, CVE-2026-58073 | Veeam Service Provider Console | Not in CISA KEV (in the EU KEV) | The Canadian Cyber Centre warned on Dec 4–5 of in-the-wild exploitation of these flaws, which were patched in August (9.3.0.35057). | [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-10-veeam-and-openemr.html) |
| CVE-2026-46300 (Fragnesia) | Palo Alto Networks PAN-OS (Linux kernel) | KEV Oct 28 | It was chained after PHP2Shell to get root on firewalls with exposed management interfaces. PAN-OS fixes came out on Nov 24. | [SecurityWeek](https://www.securityweek.com/palo-alto-networks-patches-fragnesia-flaw-used-to-root-firewalls/) |
| CVE-2026-125812 | WP Rocket (WordPress plugin) | Not in KEV | Unauthenticated RCE, exploited since Nov 25 and fixed in 3.24.2. | [Patchstack](https://patchstack.com/articles/critical-wp-rocket-rce-cve-2026-125812-under-active-attack/) |

## Affected companies watchlist

| Company or provider | Incident type | Why it is on the list | Location | Source |
|---|---|---|---|---|
| Accenture | Ransomware, supply-chain compromise | INC claims data from one client's delivery environment, and the client is unnamed. | Not stated | [SecurityWeek](https://www.securityweek.com/accenture-responds-to-inc-ransomware-groups-data-theft-claims/) |
| Akamai | Outage | Web Security Analytics latency on Dec 4. A fix was applied and is being monitored. | Global | [Outage DB](https://outagedb.com/status/akamai/2026-12-04-latency-issues-in-web-security-analytics/) |
| Cleo (EDI / managed file transfer) | Outage | A major partial outage of outbound document transmission ran Dec 4 from 1:38 to 3:46 PM CST, after the Dec 2 all-customer SFTP outage. Both are resolved. | Not stated | [Cleo status](https://stspg.io/mnln1ydbzvmm) |
| Cloudflare | Outage | Tunnel, WAN/IPsec and Cloudflare One client registration failed Dec 3 from 4:55 to 5:20 AM CST. Workflows, Pages and Workers Builds had latency in Western North America Dec 5 from 8:08 to 10:56 AM CST. Both are resolved, and data-center maintenance runs Dec 7–16. | Global; Western North America | [Cloudflare status](https://www.cloudflarestatus.com/incidents/wmdkamb5j18j) |
| CrowdStrike, Zscaler, OpenText | None found | No security incident or exploited advisory was found in the window. | Global | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| Emperador victims (Estes Express Lines, Nestlé, ShipMonk, Saia) | Ransomware | A burst of claims against logistics and consumer brands, all unverified. Estes has reported a quoting and pickup-scheduling outage. | United States; Switzerland | [Skylance](https://skylancesecurity.com/briefings/global-2026-12-06-estes-express-ransomware) |
| Fortinet | Vulnerability exposure | Exploitation of older KEV entries (CVE-2025-61624, multiple products, and FortiMail CVE-2026-104286) is still being reported. No new KEV entries this week. | Global | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| Foxconn (Hon Hai) | Ransomware | WhiteArmor's $15 million deadline is Dec 19, and Foxconn supplies Apple, Nvidia and Dell. | Taiwan | [The Register](https://www.theregister.com/cyber-crime/2026/12/03/foxconn-confirms-cyberattack-as-extortion-crew-demands-15m/5314238) |
| G.SKILL | Supply-chain compromise | Its official software downloads were redirected to malware. | Not stated | [BleepingComputer](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/) |
| JetBrains TeamCity users | Vulnerability exposure | Build agents can be hijacked, which exposes secrets and lets attackers tamper with artifacts. Attempts were seen within a day. | Global | [SecurityWeek](https://www.securityweek.com/jetbrains-teamcity-vulnerability-exploited-one-day-after-disclosure/) |
| LG Energy Solution | Outage, suspected ransomware | Global battery production was halted on Dec 6, and 7 of 15 plants, all in the US, have restarted. | South Korea (plants worldwide) | [The Record](https://therecord.media/lg-energy-cyberattack-factories) |
| Microsoft | Vulnerability exposure, outage | There is the Exchange OWA zero-day and the Azure API Management KEV entry. Separately, Teams incident TM1578723 stops some users from joining meetings, with the fix about 80% rolled out and full rollout expected before Dec 9. | Global | [The Hacker News](https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html), [M365 Archive](https://m365archive.com/health/TM1578723/) |
| Mixpanel | Breach, supply-chain compromise | Customers' analytics data may be exposed. API-secret auth for the export and query APIs is disabled, and OAuth apps were revoked. | Not stated | [BleepingComputer](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/) |
| Movistar Colombia (AS3816) | Outage | A BGP outage on Dec 3 at about 6:02 AM CST withdrew about 70% of routes and was resolved after about 1 hour 37 minutes. | Colombia | [The Intelligent](https://theintelligent.com.co/tecnologia/2026/tigo-y-movistar-restablecen-servicios-de-internet-y-movil-tras-falla-en-red-de) |
| NRG Energy | Breach | Customer names, addresses and birth dates were exposed, and the scope is still being assessed. | United States and Canada | [BleepingComputer](https://www.bleepingcomputer.com/news/security/nrg-energy-discloses-data-breach-exposing-customer-information/) |
| Oracle OCI US East, Ashburn (availability, not an attack) | Outage | A datacenter power outage ran Dec 1 at 3:31 PM CST to Dec 2 and affected dependent services such as NetSuite and Kinsta. It is resolved. | United States (Virginia) | [Outage Deck](https://outagedeck.com/incidents/oracle-cloud-multiple-services-us-east-ashburn-fd17d8bc-2026-12-03) |
| Palo Alto Networks | Vulnerability exposure | The Fragnesia and PHP2Shell chain is being used against exposed PAN-OS management interfaces. | Global | [SecurityWeek](https://www.securityweek.com/palo-alto-networks-patches-fragnesia-flaw-used-to-root-firewalls/) |
| Ping Identity | Vulnerability exposure | Two exploited PingIDM flaws, with a federal deadline of Dec 7. | Global | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog) |
| Principal Financial Group | Outage, breach (suspicious activity) | All systems were offline from Dec 2, and restoration is ongoing. Principal is a major Iowa employer and retirement-plan provider. | United States (Des Moines, Iowa) | [KCCI](https://www.kcci.com/article/principal-financial-reports-technology-disruption-in-des-moines/74624871) |
| Redwire victims (Liberty Mutual, Mount Sinai, Ochsner, LifeStance) | Ransomware, phishing, supply-chain compromise | The group emails victims' customers directly and has publication deadlines on Dec 7–8. | United States | [BleepingComputer](https://www.bleepingcomputer.com/news/security/liberty-mutual-investigates-data-breach-after-hackers-email-customers/) |
| TeamViewer | Vulnerability exposure | A maximum-severity RCE chain (CVE-2026-125690) in TeamViewer Remote, Tensor and ONE. It is not known to be exploited, but patch now. | Global | [BleepingComputer](https://www.bleepingcomputer.com/news/security/teamviewer-urges-customers-to-patch-max-severity-rce-chain/) |
| Veeam | Vulnerability exposure | Service Provider Console flaws from August are now exploited, and backup servers are common ransomware targets. | Global | [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-10-veeam-and-openemr.html) |

## Key threat actor activity

Most to least active. Counts are named victims or incidents in the sources used for this report, not a global total: the ransomware.live recent-victims feed (which reached back only to Dec 4) plus the named victims from Nov 30 to Dec 3 listed above.

| Actor or campaign | Activity, Nov 30–Dec 7 | Dates | Summary | Source |
|---|---|---|---|---|
| N0n | 43 listings (41 in the Dec 4–7 feed, plus TransUnion and Bazaarvoice) | Dec 2–7 | Bulk, mostly unnamed UK listings, plus claims against TransUnion and Bazaarvoice. | [ransomware.live](https://www.ransomware.live/recent) |
| Qilin | 12 listings (Dec 4–7 feed) | Dec 5–7 | Law firms, medical practices and small manufacturers, nine of them on Dec 6. | [ransomware.live](https://www.ransomware.live/recent) |
| h4x0r LAaB | 10 (9 in the feed, plus Mooney) | Dec 4–5 | Yachting and marine-insurance firms, plus Mooney in Italy, which confirmed an attack. | [ransomware.live](https://www.ransomware.live/recent) |
| 2027 Dataleaks | 8 listings (Dec 4–7 feed) | Dec 6 | Australian and UK legal, healthcare and financial firms. | [ransomware.live](https://www.ransomware.live/recent) |
| Redwire | 6 named victims (LifeStance, UChicago Medicine, URMC, Liberty Mutual, Ochsner, Mount Sinai) | Dec 2–6 | Emails victims' customers directly to pressure the companies, with large healthcare-data claims. | [BleepingComputer](https://www.bleepingcomputer.com/news/security/liberty-mutual-investigates-data-breach-after-hackers-email-customers/) |
| Emperador | 5 named victims (Saia, Estes Express Lines, Nestlé, ShipMonk, plus one earlier claim in the feed) | Dec 3–7 | High-profile claims against logistics and consumer brands, including an $80 million demand against Nestlé. | [ransomware.live](https://www.ransomware.live/id/TmVzdGxlQGVtcGVyYWRvcg) |
| INC | 3 (Accenture, nvidia.com, one unnamed US listing) | Dec 3–6 | Claimed Accenture client data. | [SecurityWeek](https://www.securityweek.com/accenture-responds-to-inc-ransomware-groups-data-theft-claims/) |
| Spirals; Vexy | 3 each (Dec 4–7 feed) | Dec 5–7 | Small listings in the US, Japan and Europe. | [ransomware.live](https://www.ransomware.live/recent) |
| WhiteArmor | 2 (Foxconn, McLane) | Dec 2 | Foxconn's ransom deadline is Dec 19. | [The Register](https://www.theregister.com/cyber-crime/2026/12/03/foxconn-confirms-cyberattack-as-extortion-crew-demands-15m/5314238) |
| SoulGroup; Takahashi | 2 each | Dec 4–7 | SoulGroup listed Turkish Airlines Business Class Services and Lauderdale County. Takahashi listed Graphic Packaging and Consolidated Electrical Distributors. | [ransomware.live](https://www.ransomware.live/recent) |

**Not counted:**

- **AI-enabled offensive frameworks (ARTEX and others).** CISA (Dec 1) and the FBI (Dec 5) gave no counts. Separately, The Hacker News reports that 7,596 new consoles appeared after an ARTEX takedown. ([The Hacker News](https://thehackernews.com/2026/12/fbi-warns-hackers-are-using-autonomous.html))
- **Exchange CVE-2026-145693 exploiters.** They are unattributed, and Microsoft gave no victim count. ([The Hacker News](https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html))
- **Patchwork (India-nexus).** Group-IB reports 123 targeted organizations, mainly in Pakistan, but over a period that is not limited to this window. ([The Hacker News](https://thehackernews.com/2026/12/patchwork-hackers-target-123.html))
- **Device-code phishing operator.** It is unattributed, and Huntress's totals cover all of November. ([BleepingComputer](https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants/))
- **Attackers behind Principal Financial, LG Energy Solution and TCEQ.** None of these victims has named an attacker.

## Recommended actions

1. **On-premises Exchange.** Confirm that the CVE-2026-145693 mitigation shows as applied, either through the EM Service or EOMT with the CVE-2026-42897 mitigation (`Get-ExchangeServer | Format-List Name,MitigationsApplied`). Plan to move off Exchange 2016 and 2019, which will not get a fix.
2. **Today's KEV deadline (Dec 7).** Confirm that Azure API Management (CVE-2026-139934) and PingIDM (CVE-2026-80325/80326) are patched or mitigated. Then do Acronis Backup by Dec 17 and TYPO3 by Dec 14.
3. **TeamCity On-Premises.** Update to 2026.1.7, 2026.2.3 or 2026.3. Then rotate any secrets passed to build agents and check recent artifacts for tampering.
4. **Veeam Service Provider Console.** Verify it is on 9.3.0.35057 or later.
5. **Remote-access tools.** Update TeamViewer clients for CVE-2026-125690.
6. **Palo Alto Networks.** Restrict PAN-OS management interfaces to trusted networks and apply the Fragnesia/PHP2Shell hotfixes.
7. **Principal Financial Group.** If you or your employer use it for retirement, insurance or benefits, expect service delays. Treat any "account verification" calls or emails that mention the outage as possible phishing.
8. **Vendor exposure.** Ask Mixpanel, Accenture, Foxconn and LG Energy Solution counterparts (if applicable) for exposure statements. Rotate Mixpanel service-account credentials and re-authorize OAuth integrations.
9. **Phishing risk.** Brief staff and family that Woolworths, Liberty Mutual, NRG, Osaic and DoorDash data is in criminal hands, and that Redwire emails victims' customers directly.
10. **Device-code sign-in.** Keep Entra device-code authentication blocked through Conditional Access where it is not needed, and review newly registered devices.

## Sources and limits

- **Verified live in this run:**
  - The CISA KEV catalog (released Dec 4, 1,814 entries) and the Cleo and Cloudflare status APIs.
  - The ransomware.live recent-victims feed, which covers only Dec 4–7.
  - Linked articles from BleepingComputer, SecurityWeek, The Record, The Hacker News, ABC News, KCCI, PublicTechnology and DataBreaches.net.
- **Carried from the Dec 4 briefing, the Dec 4–6 noon digests and Scout sweeps through Dec 7 at 5:34 AM CST, and not re-opened:**
  - Waterbury, Musashino, LifeStance, TransUnion, McLane, Port of Rotterdam, Octopus and Walmart.
  - Interac, Manulife, Mooney and Movistar Colombia.
  - The Teams incident, the Akamai latency and the Oracle OCI Ashburn timing.
- **Left out because only one weak source was found:**
  - The TJMG court ransomware, the B-EN-G and Allied Media incidents, and AWS Middle East outages reported only by third-party trackers.
- **Outside the 14-day window for ongoing events:**
  - The USDA farm-loan systems disruption started about Nov 16 and was still not confirmed fully restored as of early December ([Breach News](https://breachnews.com/cyber-attacks/usda-payments-system-breach/)).
  - The CHU de Bordeaux attack (Nov 22).
- **Not covered:** X was not separately searched in this run. The CISA KEV catalog had no release after Dec 4, so any Dec 7 additions are not reflected.
