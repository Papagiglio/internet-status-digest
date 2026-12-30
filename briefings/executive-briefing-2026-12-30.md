# Executive cyber briefing: Dec 23 – Dec 30, 2026

Generated Dec 30, 2026, CST.

Prepared for John Barbagallo. Attacks over the Christmas holiday shut down shared platforms such as Blackboard, exposed credentials at Citrix and Red Hat's Ansible Galaxy, and disrupted government and banking services in several countries. The window runs from Wed Dec 23, 2026 at 12:00 PM CST to Wed Dec 30, 2026 at about 12:00 PM CST. All times are Central (CST).

## Executive summary

**Shared technology providers took services offline over the holiday.** **Blackboard** shut its learning platform worldwide on Dec 26 after attackers entered a limited number of customers' environments through a single sign-on configuration issue; most customers were back by Dec 28. **Citrix** said an attacker stole credentials and other customer data from its Endpoint Management cloud on Dec 24 through a previously known Apache flaw. **Red Hat** is investigating a breach of **Ansible Galaxy**, offline since Dec 26. The **Apache Software Foundation**, **Eclipse Adoptium** and **PyPI's adalflow** package had separate incidents affecting software projects or distribution.

**Government, education and banking services were disrupted.** **Wyoming** declared a state of emergency on Dec 28 after a Christmas Day attack stole personal information, and **Slovakia's** Government Office took services offline after a cyberattack. In the **Netherlands**, BNG Bank remains unable to process some council payments, delaying welfare benefits. **Orlando Health** and **Ivanti** cloud ITSM customers are still waiting for full recovery from earlier incidents. New disclosures include **Oscar Health** (more than 8.1 million people) and **NHG Health** in Singapore (about 1.1 million).

**Several exploited flaws have deadlines over the New Year.** CISA added **19 CVEs** to its Known Exploited Vulnerabilities catalog, eight of them today in **PaperCut, Trellix and VMware vCenter**; three are due tomorrow, Dec 31. Outside KEV, the **HaloPSA Halo2Shell** flaw, which affects managed service providers, is being exploited on self-hosted servers. Ransomware.live recorded **434 leak-site listings**, led by **The Gentlemen (86)**, **N0n (56)** and **Qilin (31)**. No major new outages appeared on the AWS, Azure, Google Cloud or Oracle Cloud public status feeds, but **OpenText Zix** secure email has been unavailable since Dec 26.

> **What needs a decision this week:** Patch or isolate **SonicWall SMA1000**, **Movable Type** and **Rocket Terminal Emulator** by Dec 31, then **GLPI**, **CAREL boss** and **Nu.Validator** by Jan 1. Confirm that your managed service provider has patched or taken offline any self-hosted **HaloPSA**, and rotate credentials if you are an affected user of **Citrix Endpoint Management** cloud or **Ansible Galaxy**.

## Seven-day major cyber incident overview


Ongoing means still under investigation or still affecting service; resolved means contained. Rows marked "as of" a date were not re-checked today.

<table>
<caption><strong>Earliest to latest</strong></caption>
<thead>
<tr>
<th>Date</th>
<th>Incident</th>
<th>Summary</th>
<th>Location</th>
<th>Status</th>
<th>Source</th>
</tr>
</thead>
<tbody>
<tr>
<td>Dec 23–24</td>
<td>Kraków city hall</td>
<td>A cyberattack disrupted most municipal electronic services, including official documents, payments and public transport services. The city disconnected its IT infrastructure; no evidence of data encryption or widespread destruction was reported.</td>
<td>Poland (Kraków)</td>
<td>Ongoing (restoration, as of Dec 28)</td>
<td><a href="https://therecord.media/krakow-poland-cyberattack-outages">The Record</a></td>
</tr>
<tr>
<td>Dec 24</td>
<td><strong>NHG Health</strong></td>
<td>Unauthorized access to the CRM system reached personal data of about 1.1 million people, including national ID numbers and chronic-disease codes. Medical records, credit card details and banking information were not accessed.</td>
<td>Singapore</td>
<td>Confirmed (investigating the cause, as of Dec 24)</td>
<td><a href="https://www.channelnewsasia.com/singapore/nhg-cybersecurity-incident-personal-data-synpaxe-6735791">CNA</a></td>
</tr>
<tr>
<td>Dec 24 (disclosed; incident Dec 16–19)</td>
<td>ScyllaDB / Scylla Cloud</td>
<td>A zero-day in an internal build-monitoring service led to stolen credentials, private source code and customer data. Eleven customers were affected; the attacker returned once using credentials that had been removed from Jenkins but never revoked.</td>
<td>Not stated</td>
<td>Confirmed; second containment round (as of Dec 24)</td>
<td><a href="https://www.securityweek.com/scylladb-cloud-breach-exposes-customer-data-and-source-code/">SecurityWeek</a></td>
</tr>
<tr>
<td>Dec 24</td>
<td><strong>Citrix Endpoint Management cloud</strong></td>
<td>An attacker exploited the previously known Apache Axis flaw CVE-2026-90436 and reached customer databases, backups and service credentials. Citrix treats every stored credential and key for affected customers as exposed and moved customers to new infrastructure.</td>
<td>Not stated</td>
<td>Contained; customers asked to replace secrets</td>
<td><a href="https://www.securityweek.com/citrix-cloud-service-hacked-via-known-apache-vulnerability/">SecurityWeek</a></td>
</tr>
<tr>
<td>Dec 24</td>
<td>Eclipse Adoptium (Temurin)</td>
<td>Compromised CI bots leaked credentials and a signing key. A Temurin 17 download listing was altered for about four to five minutes; the JDK files themselves reportedly had separate signatures.</td>
<td>Global</td>
<td>Confirmed; listing altered briefly</td>
<td><a href="https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html">The Hacker News</a>, <a href="https://hol.org/blog/eclipse-temurin-adoptium-ci-compromise">HOL</a></td>
</tr>
<tr>
<td>Dec 24</td>
<td>adalflow malicious PyPI releases</td>
<td>Nine backdoored versions, 1.1.5 through 1.1.13, were uploaded over two hours and delivered a stealer targeting AI API keys, cloud credentials and SSH material.</td>
<td>Global</td>
<td>Quarantined on PyPI</td>
<td><a href="https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html">The Hacker News</a></td>
</tr>
<tr>
<td>Dec 24</td>
<td><strong>Springer Nature</strong></td>
<td>The publisher took Nature, Springer Nature Link, BioMed Central and its article-processing platform offline after detecting a cybersecurity incident. It said attackers did not access customer data and that there is no evidence research records were affected.</td>
<td>Not stated</td>
<td>Ongoing (phased restoration planned, as of Dec 28)</td>
<td><a href="https://www.bleepingcomputer.com/news/security/academic-publishing-giant-springer-nature-hit-by-cyberattack/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 24</td>
<td><strong>University of Arizona</strong></td>
<td>The university continues to investigate and restore IT systems. NetID-dependent services and campus Wi-Fi were affected; a temporary solution was arranged for winter classes.</td>
<td>United States (Tucson, Arizona)</td>
<td>Ongoing (investigating and restoring)</td>
<td><a href="https://it.arizona.edu/incident">University of Arizona UITS</a></td>
</tr>
<tr>
<td>Dec 24 (notified)</td>
<td>Mistral AI Vibe</td>
<td>An unidentified third party accessed a limited number of Vibe sandboxes created Nov 3–4, which may have held source code, uploaded files and session data. Mistral asked affected customers to rotate secrets.</td>
<td>France</td>
<td>Confirmed; affected customers notified</td>
<td><a href="https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 24–25</td>
<td><strong>Google Gemini</strong></td>
<td>An attacker stole code from Gemini 4 Hydrogen and Gemini 4 Carbon in a standalone cloud testing environment, according to Alphabet's Dec 29 SEC filing. Google blocked the access and saw no signs of model tampering or access to customer, user or training data.</td>
<td>Not stated</td>
<td>Resolved (access blocked)</td>
<td><a href="https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 25</td>
<td>Coinbase deposit-processing theft</td>
<td>Attackers exploited a Solana deposit-processing bug to steal an estimated $87.5 million of Coinbase corporate funds. Coinbase says no customer funds were affected, fixed the bug and blocked the accounts.</td>
<td>Not stated</td>
<td>Resolved (bug fixed)</td>
<td><a href="https://www.bleepingcomputer.com/news/security/coinbase-says-december-crypto-theft-didnt-affect-customers/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 25 (reported)</td>
<td>Debian Anacron backdoor</td>
<td>Google researchers found a year-old backdoor, CVE-2026-159651, in Anacron versions 2.3-46 through 2.3-53 that lets limited users gain root. Debian 13 stable is unaffected; affected packages also reached Ubuntu and Kali Linux.</td>
<td>Global</td>
<td>Confirmed</td>
<td><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 25 (disclosed; discovered Dec 19)</td>
<td>Japan Digital Agency My Number Portal</td>
<td>Disclosed unauthorized access, discovered Dec 19, that potentially exposed personal information of about 300,000 people; a smaller number had national ID and bank account numbers exposed. Several online government services were suspended.</td>
<td>Japan</td>
<td>Ongoing (investigating; restoration aimed for January)</td>
<td><a href="https://www.bleepingcomputer.com/news/security/japan-suspends-some-online-services-after-my-number-portal-breach/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 26</td>
<td>Rogers Communications</td>
<td>Notified customers of an intrusion detected Dec 20 into an internal system for internet and TV customers. Names, contact details and account numbers may have been compromised; financial data, passwords and birth dates were not exposed.</td>
<td>Canada (Ontario, New Brunswick, Newfoundland and Labrador)</td>
<td>Secured; investigating</td>
<td><a href="https://www.securityweek.com/canadian-telecom-giant-rogers-discloses-second-data-breach-of-2026/">SecurityWeek</a></td>
</tr>
<tr>
<td>Dec 26 (9:08 AM CST)</td>
<td>OpenText Zix Email Message Privacy outage</td>
<td>Email Message Privacy remains unavailable, and Secure File Share, Advanced Secure File Share and Secure Large File Add-on continue to have issues. OpenText's Dec 30 update describes ongoing restoration and does not state a cause.</td>
<td>Not stated</td>
<td>Ongoing</td>
<td><a href="https://stspg.io/bdvp28y9l5gx">OpenText status</a></td>
</tr>
<tr>
<td>Dec 26</td>
<td><strong>Blackboard global outage</strong></td>
<td>Blackboard took its learning platform offline after attackers accessed a limited number of customers' environments through a single sign-on configuration issue; some institutions' data may have been compromised. On Dec 28 it said service was back for all but a limited number of directly affected customers.</td>
<td>Global (including its US government cloud)</td>
<td>Mostly restored; affected customers still separate</td>
<td><a href="https://www.securityweek.com/blackboard-breach-triggers-global-learning-platform-outage/">SecurityWeek</a>, <a href="https://technode.global/2026/12/29/blackboard-asia-pacific-service-restoration/">TNGlobal</a></td>
</tr>
<tr>
<td>Dec 26 (attack traced to Dec 7)</td>
<td><strong>Red Hat Ansible Galaxy</strong></td>
<td>A zero-day allowed attackers to expose API tokens, GitHub tokens and administrator credentials. Galaxy has been offline since Dec 26. An independent review of 1,026 collection versions found no malicious changes, but tampering was not fully ruled out.</td>
<td>Global</td>
<td>Ongoing (investigating)</td>
<td><a href="https://www.securityweek.com/red-hat-investigating-ansible-galaxy-hack/">SecurityWeek</a></td>
</tr>
<tr>
<td>Dec 27 (reported)</td>
<td>Vodafone UK</td>
<td>Unauthorized access discovered Dec 22 affected fewer than 25,000 UK customers and may have exposed personal information, bank account details and partial payment card information.</td>
<td>United Kingdom</td>
<td>Confirmed; affected systems taken offline (as of Dec 27)</td>
<td><a href="https://www.bleepingcomputer.com/news/security/vodafone-data-breach-exposes-banking-details-of-some-uk-customers/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 27–28</td>
<td><strong>HaloPSA Halo2Shell</strong></td>
<td>Halo took its hosted platform offline after a no-login remote-code-execution flaw, CVE-2026-160777, became public, then patched and restored hosted instances. Attackers are exploiting unpatched self-hosted servers, including those run by managed service providers.</td>
<td>Global</td>
<td>Hosted service restored; self-hosted attacks ongoing</td>
<td><a href="https://www.securityweek.com/halopsa-zero-day-halo2shell-exploited-one-day-after-disclosure/">SecurityWeek</a></td>
</tr>
<tr>
<td>Dec 28</td>
<td><strong>State of Wyoming</strong></td>
<td>The governor declared a state of emergency after several cyberattacks. A Dec 25 attack exploiting web server and application flaws stole personal information of state employees and citizens. The order authorizes mobilizing the Wyoming National Guard.</td>
<td>United States (Wyoming)</td>
<td>Ongoing (state of emergency)</td>
<td><a href="https://www.bleepingcomputer.com/news/security/wyoming-declares-state-of-emergency-after-flood-of-cyberattacks/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 28</td>
<td>BNG Bank, NIBC and Ayvens</td>
<td>Three Dutch banks restricted online services from the evening of Dec 28. BNG Bank still could not process some council payments on Dec 30, delaying benefits, and NIBC shut down logins again because of "ongoing cyber activity." Whether the cases are connected is unclear.</td>
<td>Netherlands</td>
<td>Ongoing</td>
<td><a href="https://nltimes.nl/2026/12/29/possible-hacks-dutch-banks-bng-ayvens-nibc-also-experiences-login-issues">NL Times</a>, <a href="https://www.dutchnews.nl/2026/12/bank-disruption-continues-as-nibc-shuts-down-systems-again/">DutchNews</a></td>
</tr>
<tr>
<td>Dec 28</td>
<td><strong>Phoenix Contact</strong></td>
<td>The industrial automation company said a cyberattack led to data theft and business disruption, with a pattern suggesting preparations for ransomware. It has not confirmed encryption or compromise of its industrial products and expects disruption through the end of the week.</td>
<td>Germany</td>
<td>Ongoing (restoring)</td>
<td><a href="https://www.securityweek.com/industrial-automation-giant-phoenix-contact-hit-by-cyberattack/">SecurityWeek</a></td>
</tr>
<tr>
<td>Dec 28 (disclosed)</td>
<td>Samsung Electronics</td>
<td>A South Korean lawmaker, citing government agencies, said attackers breached a vendor and used stolen access to reach Samsung's cloud systems, exposing employee contact details.</td>
<td>South Korea</td>
<td>Reported; government investigation</td>
<td><a href="https://www.indiatoday.in/technology/news/story/samsung-vendor-hack-leaks-over-1600-employee-phone-numbers-145-names-3069782-2026-12-28">India Today</a></td>
</tr>
<tr>
<td>Dec 28 (6:35 PM CST)</td>
<td>WellSky Hospice &amp; Palliative / CitusHealth</td>
<td>WellSky disconnected its Hospice &amp; Palliative integration with CitusHealth after CitusHealth reported suspicious activity, and asked customers to use other ways to complete documentation.</td>
<td>Not stated</td>
<td>Ongoing (integration disconnected)</td>
<td><a href="https://stspg.io/hnjwxnmtblkn">WellSky status</a></td>
</tr>
<tr>
<td>Dec 29</td>
<td>Slovakia Government Office</td>
<td>The office supporting the prime minister and cabinet took some services offline as a precaution after a cyberattack. It said essential public services continue normally and did not identify the attacker.</td>
<td>Slovakia</td>
<td>Ongoing</td>
<td><a href="https://therecord.media/slovakia-cyberattack-government-office">The Record</a></td>
</tr>
<tr>
<td>Dec 30 (reported)</td>
<td><strong>Oscar Health</strong></td>
<td>Three separate incidents, starting in November, compromised personal, clinical and health insurance information of more than 8.1 million people, including Social Security numbers.</td>
<td>United States</td>
<td>Confirmed</td>
<td><a href="https://www.securityweek.com/oscar-health-data-breach-impacts-8-1-million-people/">SecurityWeek</a></td>
</tr>
<tr>
<td>Dec 30 (reported)</td>
<td>ezTaxReturn</td>
<td>Oregon and Wisconsin state listings show a Dec 10 breach affecting about 2.6 million customers; exposed data includes Social Security numbers, W-2 details and other tax documents. Wisconsin listed Dec 21 as its public notification date.</td>
<td>United States</td>
<td>Confirmed through state listings</td>
<td><a href="https://www.securityweek.com/eztaxreturn-data-breach-impacts-2-6-million-people/">SecurityWeek</a></td>
</tr>
<tr>
<td>Dec 30 (reported)</td>
<td>Apache Software Foundation</td>
<td>Attackers exploited CVE-2026-149407 in a public Apache Syncope demo and reached internal systems, backups and credentials; discovered Dec 8. ASF replaced potentially exposed credentials and found no evidence that project source code or releases were exposed.</td>
<td>Not stated</td>
<td>Resolved (contained)</td>
<td><a href="https://www.bleepingcomputer.com/news/security/apache-software-foundation-discloses-breach-resets-credentials/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 30 (reported)</td>
<td>Princess Cruises impersonation phishing</td>
<td>Phishing emails use accurate customer reservation details to trick customers into sharing credit card information. It is unclear how the attackers obtained the data.</td>
<td>Not stated</td>
<td>Ongoing phishing campaign</td>
<td><a href="https://www.bleepingcomputer.com/news/security/princess-cruises-phishing-emails-use-real-customer-booking-data/">BleepingComputer</a></td>
</tr>
</tbody>
</table>

### Ongoing events

These incidents started on or after Dec 16, 2026 (past 14 days), are still open as of Dec 30, 2026, and are not in the seven-day overview above. Earliest start first. Unverified claims are marked.

| Victim | Started | Summary | Status | Location | Source |
|---|---|---|---|---|---|
| Ivanti IT Service Management (cloud) | Dec 17 | Attackers stole customer integration credentials. Ivanti suspended its cloud ITSM service to contain the incident and is asking customers to rotate credentials shared with the platform. | Ongoing (service suspended) | Global (began in Ivanti's Washington region, United States) | [Ivanti cloud status](https://status.ivanticloud.com/incidents/zjskqxlv6tcq) |
| CSG / CSG Forte | Dec 17 | Security incident that CSG previously described as a suspected AI-assisted cyberattack disrupted billing and payments. At 9:00 AM CST Dec 30, CSG said additional customers were returning each day and timing still varies. | Ongoing (staged restoration) | United States | [CSG service update](https://www.csgi.com/csg-service-update), [Forte status](https://status.forte.net/incidents/wzjdg4q11kvh) |
| AdvancedMD | Dec 17 | Healthcare software platform was taken offline after unauthorized activity. At 11:45 AM CST Dec 30 several reporting features were restored, but Analytics remained unavailable; some clients also saw end-of-day automation run multiple times. | Mostly restored; recovery ongoing | United States | [AdvancedMD status](https://status.advancedmd.com/incidents/nssrqblm2jqv) |
| WellSky Personal Care | Dec 17 | Personal Care returned Dec 21 after WellSky took platforms offline over suspicious activity. As of 9:41 AM CST Dec 30, a small number of features, including custom forms and Checkr, were still being restored. | Restored; remaining items in progress | United States (Kansas headquarters) | [WellSky status](https://stspg.io/rh3r5qjggwlc) |
| KFC Japan | Dec 18 | Unauthorized access to a third-party cloud analytics service may have exposed data for up to about 17.45 million app members, including prepaid card numbers and PINs. The actual number affected is not confirmed. Disclosed Dec 23. | Access blocked; investigation ongoing | Japan | [KFC Japan](https://www.kfc.co.jp/notices/5fVyQ8CSOOJSgO4T7r2qVP) |
| Cloudflare One (WARP) users | Dec 18 | Incorrect geolocation reports some connections as coming from the wrong country, which can block Microsoft 365 sign-ins for organizations that restrict access by location. | Investigating (minor) | Global | [Cloudflare status](https://www.cloudflarestatus.com/incidents/qknwl1v68721) |
| Akamai Guardicore | Dec 20 (posted) | Akamai is investigating limited unauthorized access to its Guardicore environment and said it had no evidence of access to any customer environment. | Investigating (no update since Dec 20) | Not stated | [Akamai status](https://stspg.io/39tngsgcbblc) |
| Cegid | Dec 20 | The French accounting software firm shut down its CRB and CSB bank-connection platforms after detecting unauthorized access. Qonto reported low-value testing attempts on a very limited number of connected customer accounts. | Ongoing (investigating, as of Dec 23) | France (Lyon) | [The Record](https://therecord.media/hackers-test-bank-accounts-after-cyberattack-on-french-accounting-firm) |
| FreshBooks | Dec 20 | Core FreshBooks services are back after the Dec 17 security threat, but FreshBooks MCP, unavailable since Dec 20, is still listed as unavailable. | Core services resolved; MCP unavailable | Not stated | [FreshBooks status](https://stspg.io/blm3mjt2j0h0) |
| Orlando Health | Dec 20 | Systems were taken offline after what Orlando Health described as an attack using Artex, an AI hacking tool. On Dec 29 the health system said it aimed to bring systems back by Thursday morning, Dec 31. | Ongoing (restoration targeted Dec 31) | United States (Orlando, Florida) | [WBRC](https://www.wbrc.com/2026/12/29/orlando-health-aims-have-systems-back-online-by-thursday-morning-after-cyberattack/) |
| HelloFresh | Dec 21 | HelloFresh said unauthorized actors used AI-powered methods to access some customer information across its brands, possibly including names, contact details and orders. Full payment details and passwords were not exposed. | Ongoing (investigating, as of Dec 24) | Not stated | [Global News](https://globalnews.ca/news/12205710/hellofresh-ai-security-incident-customer-info/) |
| AstraZeneca | Dec 30 (listed) | Red John listed AstraZeneca and threatened to post data after a 30-day period. The group also listed Sanofi, Takeda and Chiesi the same morning. | Unverified claim | United Kingdom | [ransomware.live](https://www.ransomware.live/id/QXN0cmFaZW5lY2FAUmVkIEpvaG4) |

## Critical events

| Date | Event | Why it ranks here | Location | Source |
|---|---|---|---|---|
| Dec 24 | Citrix Endpoint Management cloud breach | Stored directory, certificate, VPN and Wi-Fi credentials may be exposed for customers of a device-management service; the entry point was a flaw CISA had listed as exploited since Nov 18. | Not stated | [SecurityWeek](https://www.securityweek.com/citrix-cloud-service-hacked-via-known-apache-vulnerability/) |
| Dec 26 | Red Hat Ansible Galaxy breach | An attacker obtained administrator credentials for the main public registry of Ansible automation code, creating a risk of tampered automation packages. | Global | [SecurityWeek](https://www.securityweek.com/red-hat-investigating-ansible-galaxy-hack/) |
| Dec 26 | Blackboard global outage | A worldwide shutdown affected educational institutions across several continents and Blackboard's US government cloud. | Global | [SecurityWeek](https://www.securityweek.com/blackboard-breach-triggers-global-learning-platform-outage/), [TNGlobal](https://technode.global/2026/12/29/blackboard-asia-pacific-service-restoration/) |
| Dec 27–28 | HaloPSA Halo2Shell exploitation | Managed service providers use HaloPSA, so a compromise can expose access to many downstream customers. | Global | [SecurityWeek](https://www.securityweek.com/halopsa-zero-day-halo2shell-exploited-one-day-after-disclosure/) |
| Dec 28 | Wyoming state of emergency | A state government mobilized emergency powers after repeated intrusions and theft of personal information. | United States (Wyoming) | [BleepingComputer](https://www.bleepingcomputer.com/news/security/wyoming-declares-state-of-emergency-after-flood-of-cyberattacks/) |
| Dec 30 | Eight exploited flaws added to CISA KEV | Six of today's additions, in PaperCut, Trellix HX and VMware vCenter, have a federal deadline of Jan 2, 2027. | Global | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |

## Ransomware victims

Earliest to latest by date first recorded by ransomware.live in the Dec 23 – Dec 30 window, or by disclosure for confirmed incidents. Leak-site listings are unverified unless independently confirmed. The table shows selected notable victims.

| Date | Victim | Group | Location | Status | Summary | Source |
|---|---|---|---|---|---|---|
| Dec 23 | Alphabet | N0n | United States | Claim only (unverified) | N0n claims to have exposed a set of about 5.42 million YouTube Music audience records described as October 2022 data. This listing is separate from the Gemini code theft Google disclosed on Dec 29. | [ransomware.live](https://www.ransomware.live/id/QWxwaGFiZXRATjBu) |
| Dec 23 | Lancer Insurance | Everest | Not stated | Claim only (unverified) | Listed by Everest; the tracker does not state a country. | [ransomware.live](https://www.ransomware.live/id/TGFuY2VyIEluc3VyYW5jZUBldmVyZXN0) |
| Dec 24 | Navient | Redwire | United States | Claim only (unverified) | Redwire claims data on about 1.1 million borrowers. | [ransomware.live](https://www.ransomware.live/id/TmF2aWVudEBSZWR3aXJl) |
| Dec 24 | Intermountain Health | Redwire | United States | Claim only (unverified) | Listed by Redwire, which named several healthcare and insurance organizations on Dec 24. | [ransomware.live](https://www.ransomware.live/id/SW50ZXJtb3VudGFpbiBIZWFsdGhAUmVkd2lyZQ) |
| Dec 24 | Conduent Incorporated | Falcon | United States | Claim only (unverified) | Falcon issued a final deadline and threatened to publish data. | [ransomware.live](https://www.ransomware.live/id/Q29uZHVlbnQgSW5jb3Jwb3JhdGVkQEZhbGNvbg) |
| Dec 25 | Instacart | Emperador | United States | Claim only (unverified) | Emperador claims an internal data set from the grocery delivery company. | [ransomware.live](https://www.ransomware.live/id/SW5zdGFjYXJ0QGVtcGVyYWRvcg) |
| Dec 25 | Comcast | The Cabal | United States | Claim only (unverified) | The Cabal listing says a 422.1 MB sample was published. | [ransomware.live](https://www.ransomware.live/id/Q29tY2FzdEBUaGVDYWJhbA) |
| Dec 27 | LyondellBasell | WhiteArmor | Netherlands | Claim only (unverified) | Listed by WhiteArmor, the extortion group previously associated with the Foxconn and McLane claims. | [ransomware.live](https://www.ransomware.live/id/THlvbmRlbGxCYXNlbGxAV2hpdGVhcm1vcg) |
| Dec 27 | Vizient | X Corp | United States | Claim only (unverified) | The group recorded as "X Corp" claims 12.3 GB of records from the healthcare purchasing organization. | [ransomware.live](https://www.ransomware.live/id/VklaSUVOVCBJTkNAWCBDb3Jw) |
| Dec 27 | Nordstrom | X Corp | United States | Claim only (unverified) | The group recorded as "X Corp" claims 63 GB of product and staffing data. | [ransomware.live](https://www.ransomware.live/id/Tk9SRFNUUk9NQFggQ29ycA) |
| Dec 27 | Geisinger | N0n | United States | Claim only (unverified) | N0n claims patient portal records with health information. | [ransomware.live](https://www.ransomware.live/id/R2Vpc2luZ2VyQE4wbg) |
| Dec 28 | Phoenix Contact | Not stated | Germany | Confirmed intrusion and data theft; no encryption confirmed | Company said the attack pattern suggests preparations for a ransomware attack. | [SecurityWeek](https://www.securityweek.com/industrial-automation-giant-phoenix-contact-hit-by-cyberattack/) |
| Dec 28 | Deloitte | Wasp | United States | Claim only (unverified) | Wasp listed Deloitte. The listing does not say whether this relates to the payroll breach Deloitte disclosed earlier in December. | [ransomware.live](https://www.ransomware.live/id/RGVsb2l0dGVAV2FzcA) |
| Dec 28 | KKR | Paradox | United States | Claim only (unverified) | Paradox posted a final demand to KKR. | [ransomware.live](https://www.ransomware.live/id/S0tSQFBhcmFkb3g) |
| Dec 29 | TriHealth | Wasp | United States (Cincinnati, Ohio) | Claim only (unverified) | Wasp listed the Cincinnati health system. | [ransomware.live](https://www.ransomware.live/id/VHJpSGVhbHRoQFdhc3A) |
| Dec 29 | Chewy | Falcon | United States | Claim only (unverified) | Falcon claims customer personal information and order records. | [ransomware.live](https://www.ransomware.live/id/Q2hld3ksIEluY0BGYWxjb24) |
| Dec 29 | Fujifilm | Climax Inc | Japan | Claim only (unverified) | Listed by Climax Inc without further detail. | [ransomware.live](https://www.ransomware.live/id/RnVqaWZpbG1AQ2xpbWF4IEluYw) |
| Dec 29 | Blue Cross and Blue Shield of Illinois | N0n | United States | Claim only (unverified) | N0n claims member and claims records. It listed five Blue Cross Blue Shield organizations on the evening of Dec 29, including Montana, Oklahoma, Texas and Arizona. | [ransomware.live](https://www.ransomware.live/id/Qmx1ZSBDcm9zcyBhbmQgQmx1ZSBTaGllbGQgb2YgSWxsaW5vaXNATjBu) |
| Dec 29 | CommonSpirit Health | OBSOFT | United States | Claim only (unverified) | OBSOFT marked its CommonSpirit Health listing as exposed and claimed records for about 1.24 million portal patients. | [ransomware.live](https://www.ransomware.live/id/Q29tbW9uU3Bpcml0QE9CU09GVA) |
| Dec 30 | AstraZeneca | Red John | United Kingdom | Claim only (unverified) | Red John threatened to post AstraZeneca data after 30 days and listed three other pharmaceutical companies on the same morning. | [ransomware.live](https://www.ransomware.live/id/QXN0cmFaZW5lY2FAUmVkIEpvaG4) |

N0n's Dec 6–7 claim against Oracle was rechecked on ransomware.live and SOCRadar. The listing is unchanged, and no Oracle statement was found, so the stale item is omitted.

## Actively exploited vulnerabilities

### Added to the CISA KEV catalog, Dec 23 – Dec 30

CISA added **19 CVEs** in this window. The live catalog is version 2026.12.30 (released 9:51 AM CST Dec 30) with 1,882 entries. CISA announced the Dec 23 additions at 12:53 PM CST that day.

| Date added | CVE | Vendor / product | Federal due date | Summary | Location | Source |
|---|---|---|---|---|---|---|
| Dec 23 | CVE-2026-156441 | Quantum CatDV | Dec 26 (passed) | Missing authentication lets an unauthenticated attacker create an administrator account. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/23/cisa-adds-four-known-exploited-vulnerabilities-catalog) |
| Dec 23 | CVE-2026-156442 | Quantum CatDV | Dec 26 (passed) | SQL injection that a highly privileged authenticated user can use to affect data confidentiality and integrity. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/23/cisa-adds-four-known-exploited-vulnerabilities-catalog) |
| Dec 23 | CVE-2026-125615 | Six Apart Movable Type | Dec 26 (passed) | OS command injection in Movable Type. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/23/cisa-adds-four-known-exploited-vulnerabilities-catalog) |
| Dec 23 | CVE-2026-144980 | Six Apart Movable Type | Dec 26 (passed) | Unauthenticated attackers can obtain sensitive information through Data API list endpoints. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/23/cisa-adds-four-known-exploited-vulnerabilities-catalog) |
| Dec 28 | CVE-2026-155261 | Rocket Software Rocket Terminal Emulator | Dec 31 | Missing authentication in RTE Web lets an unauthenticated attacker connect to otherwise unreachable hosts. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/28/cisa-adds-three-known-exploited-vulnerabilities-catalog) |
| Dec 28 | CVE-2026-139968 | Six Apart Movable Type | Dec 31 | Code injection may let an unauthenticated remote attacker run arbitrary Perl code. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/28/cisa-adds-three-known-exploited-vulnerabilities-catalog) |
| Dec 28 | CVE-2026-152654 | SonicWall SMA1000 Appliances | Dec 31 | Authentication bypass in the management console REST API lets a remote attacker read configuration and change security settings. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/28/cisa-adds-three-known-exploited-vulnerabilities-catalog) |
| Dec 29 | CVE-2026-149358 | CAREL boss Supervisors | Jan 1, 2027 | Predictable built-in privileged credentials give administrative access to building supervisors for refrigeration and HVAC. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog) |
| Dec 29 | CVE-2020-15175 | GLPI Project / Teclib GLPI | Jan 1, 2027 | Unauthenticated attacker can remove file-directory protections, potentially exposing logs and administrator sessions. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog) |
| Dec 29 | CVE-2026-161211 | Validator Nu.Validator | Jan 1, 2027 | A malicious schema can let an unauthenticated remote attacker run commands on a checker service. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog) |
| Dec 29 | CVE-2026-52728 | pluginsGLPI GenericObject | Jan 1, 2027 | Code injection in the GenericObject plugin, observed chained with another weakness for unauthenticated remote code execution. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog) |
| Dec 30 | CVE-2026-149566 | Broadcom VMware vCenter | Jan 2, 2027 | OS command injection in the sendmail workflow, usable by an authenticated attacker with administrative privileges. CISA forensic triage: yes. | Not stated | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| Dec 30 | CVE-2026-160616 | PaperCut NG/MF | Jan 13, 2027 | An authenticated nonprivileged user can modify restricted configuration and security settings. | Not stated | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| Dec 30 | CVE-2026-160618 | PaperCut NG/MF | Jan 13, 2027 | A privileged attacker can write files to locations writable by the PaperCut Application Server account. | Not stated | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| Dec 30 | CVE-2026-160619 | PaperCut MF | Jan 2, 2027 | Deserialization flaw can allow code execution with Application Server privileges. CISA forensic triage: yes. | Not stated | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| Dec 30 | CVE-2026-94182 | PaperCut NG/MF | Jan 2, 2027 | Weak authentication in Release Station XML-RPC lets an unauthenticated remote attacker obtain a valid authentication token. CISA forensic triage: yes. | Not stated | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| Dec 30 | CVE-2026-107101 | Trellix HX Console | Jan 2, 2027 | Authentication bypass caused by improper Host header validation; can be chained with the other two Trellix flaws. | Not stated | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| Dec 30 | CVE-2026-107105 | Trellix HX Console | Jan 2, 2027 | Authentication bypass lets an unauthenticated remote attacker upload files to the security-content update directory. | Not stated | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| Dec 30 | CVE-2026-13403 | Trellix HX Console | Jan 2, 2027 | Server-side request forgery in an unauthenticated PDF generation endpoint; can lead to arbitrary command execution. CISA forensic triage: yes. | Not stated | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |

### Exploited this week but not newly added to KEV

| CVE | Vendor / product | KEV status | Summary | Location | Source |
|---|---|---|---|---|---|
| CVE-2026-160777 | HaloPSA (Halo2Shell) | Not in KEV | Unauthenticated remote code execution exploited one day after public disclosure. Hosted instances are patched; self-hosted servers remain under attack. | Global | [SecurityWeek](https://www.securityweek.com/halopsa-zero-day-halo2shell-exploited-one-day-after-disclosure/) |
| CVE-2026-81735 | ByteDance UI-TARS | Not in KEV | CVSS 10.0 missing-authentication flaw allows unauthenticated command execution. The Hacker News reported on Dec 29 that three npm packages were still unpatched. | Not stated | [BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-rce-flaw-in-bytedance-ai-agent/), [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html) |
| Not stated | SOGo (mailcow) | Not in KEV | mailcow warned on Dec 28 of attacks on a SOGo flaw that lets an unauthenticated attacker read files, which can give access to every mailbox on the server. | Not stated | [The Hacker News](https://thehackernews.com/2026/12/mailcow-warns-of-attacks-targeting-sogo.html) |
| CVE-2026-90436 | Apache Axis 1.x (used by Citrix Endpoint Management) | KEV Nov 18, due Nov 21 | Previously known unauthenticated remote-code-execution flaw in discontinued software; used in the Dec 24 Citrix cloud breach. | Not stated | [SecurityWeek](https://www.securityweek.com/citrix-cloud-service-hacked-via-known-apache-vulnerability/) |

## Affected companies watchlist

Alphabetized. Location is "Global" where worldwide and "Not stated" where unknown.

| Company or provider | Incident type | Why it is on the list | Location | Source |
|---|---|---|---|---|
| adalflow (Python package) | Supply-chain compromise | Nine malicious adalflow releases on PyPI delivered a credential stealer. | Global | [The Hacker News](https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html) |
| AdvancedMD | Breach / outage | Still restoring some reporting and end-of-day functions after the Dec 17 security incident; check for duplicate end-of-day automation runs. | United States | [AdvancedMD status](https://status.advancedmd.com/incidents/nssrqblm2jqv) |
| Akamai | Outage; breach | Edge Delivery issues related to Edge Workers began at 9:10 AM CST Dec 30 and were still being fixed at 11:29 AM CST. The Dec 29 security-configuration activation delay is resolved. The Dec 20 Guardicore investigation remains open. | Not stated | [Akamai status](https://stspg.io/ymb9sp7ymdnk), [Akamai status](https://stspg.io/39tngsgcbblc) |
| Apache Software Foundation | Breach, vulnerability exposure | Internal systems, backups and credentials were accessed through a public Syncope demo; credentials were replaced. | Not stated | [BleepingComputer](https://www.bleepingcomputer.com/news/security/apache-software-foundation-discloses-breach-resets-credentials/) |
| Blackboard | Breach, outage | Worldwide learning-platform outage; restored for most customers on Dec 28, with directly affected customers handled separately. | Global | [SecurityWeek](https://www.securityweek.com/blackboard-breach-triggers-global-learning-platform-outage/), [TNGlobal](https://technode.global/2026/12/29/blackboard-asia-pacific-service-restoration/) |
| BNG Bank, NIBC and Ayvens | Outage, security incident | Dutch banking disruptions since Dec 28; BNG Bank delays are holding up some municipal benefit payments. | Netherlands | [NL Times](https://nltimes.nl/2026/12/29/possible-hacks-dutch-banks-bng-ayvens-nibc-also-experiences-login-issues), [DutchNews](https://www.dutchnews.nl/2026/12/bank-disruption-continues-as-nibc-shuts-down-systems-again/) |
| Broadcom VMware | Vulnerability exposure | vCenter CVE-2026-149566 was added to KEV on Dec 30, due Jan 2, 2027. | Not stated | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| Citrix | Breach, credential exposure | Endpoint Management cloud customers need to replace potentially compromised secrets. | Not stated | [SecurityWeek](https://www.securityweek.com/citrix-cloud-service-hacked-via-known-apache-vulnerability/) |
| Cloudflare | Outage (availability, not a reported attack) | Minor regional and service incidents during the week, all resolved; the Dec 18 WARP geolocation issue remains open. | Global | [Cloudflare status](https://www.cloudflarestatus.com/api/v2/incidents.json) |
| Coinbase | Financial theft | Lost an estimated $87.5 million in corporate funds on Dec 25; says customer funds were unaffected. | Not stated | [BleepingComputer](https://www.bleepingcomputer.com/news/security/coinbase-says-december-crypto-theft-didnt-affect-customers/) |
| CSG / CSG Forte | Breach, outage | Staged restoration of billing and payment services continued as of 9:00 AM CST Dec 30. | United States | [CSG service update](https://www.csgi.com/csg-service-update), [Forte status](https://status.forte.net/incidents/wzjdg4q11kvh) |
| Debian, Ubuntu and Kali Linux users | Supply-chain compromise | Backdoored Anacron package versions allow privilege escalation. | Global | [BleepingComputer](https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/) |
| Eclipse Adoptium | Supply-chain compromise | Leaked signing key was used to alter a Temurin 17 download listing briefly on Dec 24. | Global | [The Hacker News](https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html), [HOL](https://hol.org/blog/eclipse-temurin-adoptium-ci-compromise) |
| Google | Breach, data extortion claim | Confirmed theft of Gemini 4 model code from a testing environment. N0n separately made an unverified claim about older YouTube Music audience data. | Not stated; United States (N0n listing) | [BleepingComputer](https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/), [ransomware.live](https://www.ransomware.live/id/QWxwaGFiZXRATjBu) |
| Halo | Vulnerability exposure, outage | Halo2Shell is being exploited against unpatched self-hosted HaloPSA servers; hosted instances are patched. | Global | [SecurityWeek](https://www.securityweek.com/halopsa-zero-day-halo2shell-exploited-one-day-after-disclosure/) |
| Ivanti | Breach, credential exposure, outage | Cloud ITSM remains suspended following the theft of customer integration credentials. | Global (began in Washington region, United States) | [Ivanti cloud status](https://status.ivanticloud.com/incidents/zjskqxlv6tcq) |
| KFC Japan | Breach (third party) | Up to about 17.45 million app members may be affected, including prepaid card numbers and PINs. | Japan | [KFC Japan](https://www.kfc.co.jp/notices/5fVyQ8CSOOJSgO4T7r2qVP) |
| Microsoft | Vulnerability exposure | Published security update entries on Dec 28–29, and previously warned of an unpatched Windows SMB flaw that can defeat SMB signing. No Microsoft flaw was added to KEV in this window. | Global | [Microsoft MSRC](https://msrc.microsoft.com/update-guide/), [The Register](https://www.theregister.com/security/2026/12/24/apply-mitigations-now-for-this-unpatched-windows-smb-bug/5318418) |
| Mistral AI | Breach, outage | Asked affected Vibe customers to rotate secrets. A separate service outage ran from 6:57 PM CST Dec 25 to 7:41 PM CST Dec 26. | France; outage location not stated | [BleepingComputer](https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/), [Mistral status](https://status.mistral.ai/api/v2/incidents.json) |
| NHG Health | Breach | Personal data of about 1.1 million people accessed in its CRM system. | Singapore | [CNA](https://www.channelnewsasia.com/singapore/nhg-cybersecurity-incident-personal-data-synpaxe-6735791) |
| OpenText | Outage | Zix Email Message Privacy unavailable since 9:08 AM CST Dec 26; related secure file-sharing services also affected. | Not stated | [OpenText status](https://stspg.io/bdvp28y9l5gx) |
| Orlando Health | AI-enabled cyberattack, outage | Aims to bring systems back online by the morning of Dec 31 after an Artex attack. | United States (Orlando, Florida) | [WBRC](https://www.wbrc.com/2026/12/29/orlando-health-aims-have-systems-back-online-by-thursday-morning-after-cyberattack/) |
| Oscar Health | Breach | More than 8.1 million people affected by three incidents. | United States | [SecurityWeek](https://www.securityweek.com/oscar-health-data-breach-impacts-8-1-million-people/) |
| Palo Alto Networks | Vulnerability exposure (informational) | Dec 24 informational bulletin PAN-SA-2026-0006 assesses the impact of open-source CVEs on PAN-OS. | Global | [Palo Alto Networks](https://security.paloaltonetworks.com/PAN-SA-2026-0006) |
| PaperCut | Vulnerability exposure | Four NG/MF flaws were added to KEV on Dec 30. Fixes are in 26.0.8 and 25.0.15; there is no fix for 24.x or earlier. | Global | [PaperCut](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/) |
| Phoenix Contact | Ransomware (suspected), data theft | Industrial automation supplier reported data theft and expects disruption through the end of the week. | Germany | [SecurityWeek](https://www.securityweek.com/industrial-automation-giant-phoenix-contact-hit-by-cyberattack/) |
| Red Hat (Ansible Galaxy) | Breach, supply-chain compromise | Registry offline since Dec 26; tokens and administrator credentials were exposed. | Global | [SecurityWeek](https://www.securityweek.com/red-hat-investigating-ansible-galaxy-hack/) |
| Rogers Communications | Breach | Internet and TV customer data may have been compromised in three provinces. | Canada (Ontario, New Brunswick, Newfoundland and Labrador) | [SecurityWeek](https://www.securityweek.com/canadian-telecom-giant-rogers-discloses-second-data-breach-of-2026/) |
| Samsung Electronics | Supply-chain compromise, breach | A lawmaker said attackers entered Samsung's cloud through a vendor and exposed employee contact details. | South Korea | [India Today](https://www.indiatoday.in/technology/news/story/samsung-vendor-hack-leaks-over-1600-employee-phone-numbers-145-names-3069782-2026-12-28) |
| ScyllaDB | Breach | Eleven Scylla Cloud customers affected by a zero-day intrusion from Dec 16–19. | Not stated | [SecurityWeek](https://www.securityweek.com/scylladb-cloud-breach-exposes-customer-data-and-source-code/) |
| Slovakia Government Office | Government cyberattack, outage | Some services taken offline; essential public services continue. | Slovakia | [The Record](https://therecord.media/slovakia-cyberattack-government-office) |
| SonicWall | Vulnerability exposure | SMA1000 authentication bypass CVE-2026-152654 is due for federal remediation Dec 31. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/28/cisa-adds-three-known-exploited-vulnerabilities-catalog) |
| Springer Nature | Cyberattack, outage | Publishing and article-processing platforms taken offline after the Dec 24 incident. | Not stated | [BleepingComputer](https://www.bleepingcomputer.com/news/security/academic-publishing-giant-springer-nature-hit-by-cyberattack/) |
| Trellix | Vulnerability exposure | Three chainable Trellix HX Console flaws were added to KEV on Dec 30, due Jan 2, 2027. | Not stated | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| University of Arizona | Cyberattack, outage | Still restoring systems after the Dec 24 incident. | United States (Tucson, Arizona) | [University of Arizona UITS](https://it.arizona.edu/incident) |
| Vodafone | Breach | Fewer than 25,000 UK customers affected. | United Kingdom | [BleepingComputer](https://www.bleepingcomputer.com/news/security/vodafone-data-breach-exposes-banking-details-of-some-uk-customers/) |
| WellSky | Security incident (third party), outage | Disconnected the CitusHealth integration on Dec 28; a few Personal Care features remain to be restored. | Not stated | [WellSky status](https://stspg.io/hnjwxnmtblkn), [WellSky status](https://stspg.io/rh3r5qjggwlc) |
| Wyoming state government | Government cyberattack, data theft | State of emergency declared Dec 28 after personal information was stolen. | United States (Wyoming) | [BleepingComputer](https://www.bleepingcomputer.com/news/security/wyoming-declares-state-of-emergency-after-flood-of-cyberattacks/) |

## Threat actor activity

Sorted most to least active by ransomware.live leak-site listings discovered between Dec 23 at 12:00 PM CST and Dec 30 at about 12:00 PM CST (**434 total listings** across 69 groups). These are listings, including repeated or redacted entries, not confirmed breaches. Locations are the countries recorded for the listed victims. N0n and Everest are counted separately.

| Actor or campaign | Activity, Dec 23–30 | Dates | Summary | Location | Source |
|---|---|---|---|---|---|
| The Gentlemen | 86 listings | Dec 24, 25, 26, 29 | Sante Health System, Rexel USA, SouthGobi Resources and Oakwood Communities. | United States (32), Germany (7), United Kingdom (5); 42 other listings in other countries | [ransomware.live](https://www.ransomware.live/id/WU9OR0xJIEJlbHRpbmdAdGhlZ2VudGxlbWVu) |
| N0n | 56 listings | Dec 23, 25, 27, 28, 29 | Alphabet, Geisinger and five Blue Cross Blue Shield organizations. Counted separately from Everest. | United States (36), Canada (4), France (2); 12 other listings in other countries; 2 not stated | [ransomware.live](https://www.ransomware.live/id/QWZmaW5pdGl2QE4wbg) |
| Qilin | 31 listings | Dec 23, 24, 25, 26, 27, 28, 29, 30 | Canadian Fruit & Produce, PSALM Corporation and smaller businesses across several countries. | United States (12), Canada (3), Taiwan (3); 10 other listings in other countries; 3 not stated | [ransomware.live](https://www.ransomware.live/group/qilin) |
| Wasp | 24 listings | Dec 27, 28, 29 | Deloitte, TriHealth, Care New England, Ville de Lausanne and other public-sector and healthcare targets. | United States (13), Canada (2), Switzerland (1); 8 other listings in other countries | [ransomware.live](https://www.ransomware.live/id/VmlsbGUgZGUgTGF1c2FubmVAV2FzcA) |
| Everest | 17 listings | Dec 23, 25 | Mostly legal, insurance and financial-services firms, including Lancer Insurance and Hamilton Insurance Group. Counted separately from N0n. | United States (3); 14 not stated | [ransomware.live](https://www.ransomware.live/group/everest) |
| Exodus | 14 listings | Dec 26, 27, 30 | Mostly Mexican targets, including Seguros Banorte, GNP and AGUAKAN entries. | Mexico (12), Brazil (1), Argentina (1) | [ransomware.live](https://www.ransomware.live/id/UG9kZXIgSnVkaWNpYWwgZGUgYmFqYSBjYWxpZm9ybmlhQEV4b2R1cw) |
| Booba Project | 11 listings | Dec 24, 29 | Los Angeles Homeless Services Authority, Access Health Louisiana and Galax Police Dept. | United States (9), Luxembourg (1), Netherlands (1) | [ransomware.live](https://www.ransomware.live/id/TGlld2VuIERvYmF1c3NlbkBCb29iYSBQcm9qZWN0) |
| Rhysida | 11 listings | Dec 24, 25, 27, 29, 30 | University Hospitals Health System, Ventec Life Systems and Waller County Sheriff Office. | United States (7), Israel (1), United Kingdom (1); 1 other listing in another country; 1 not stated | [ransomware.live](https://www.ransomware.live/group/rhysida) |
| LockBit 5 | 9 listings | Dec 24, 26, 29 | Entries listed mainly by domain name. | United States (1), Taiwan (1), Brazil (1); 5 other listings in other countries; 1 not stated | [ransomware.live](https://www.ransomware.live/group/lockbit5) |
| Play | 9 listings | Dec 23, 28 | CARSTAR and smaller businesses. | United States (4), Canada (3), United Kingdom (1); 1 other listing in another country | [ransomware.live](https://www.ransomware.live/group/play) |
| Red John | 9 listings | Dec 30 | Sanofi, Takeda, AstraZeneca and Chiesi, plus redacted entries, all on Dec 30. | France (1), Japan (1), United Kingdom (1); 1 other listing in another country; 5 not stated | [ransomware.live](https://www.ransomware.live/id/U2Fub2ZpQFJlZCBKb2hu) |
| Gunra | 8 listings | Dec 27 | Smaller businesses, including Blokland Coldstores. | South Korea (3), Netherlands (1), Taiwan (1); 3 other listings in other countries | [ransomware.live](https://www.ransomware.live/id/Qmxva2xhbmQgQ29sZHN0b3Jlc0BndW5yYQ) |
| Mimori | 8 listings | Dec 27 | Law and financial firms, including Steptoe & Johnson, Apex Group and Blank Rome. | United States (5), Bermuda (1), Ireland (1); 1 other listing in another country | [ransomware.live](https://www.ransomware.live/id/U3RlcHRvZSAmIEpvaG5zb25ATWltb3Jp) |
| Payload | 8 listings | Dec 26, 28 | Mostly German businesses and manufacturing firms. | Germany (5), Italy (2), Spain (1) | [ransomware.live](https://www.ransomware.live/id/TGFobnRlY2huaWsgR21iSEBwYXlsb2Fk) |
| Redwire | 7 listings | Dec 24, 26 | Healthcare, insurance and finance: Intermountain Health, Navient, Regence, Premier Inc and Blue KC. | United States (7) | [ransomware.live](https://www.ransomware.live/id/TmF2aWVudEBSZWR3aXJl) |
| Vantacore | 7 listings | Dec 26 | A single batch of listings on Dec 26, including Akom and Sintek-NN. | Russia (6), India (1) | [ransomware.live](https://www.ransomware.live/id/QVNDT0BWYW50YWNvcmU) |
| Vexy Ransomware | 7 listings | Dec 23, 24 | Smaller businesses and two unnamed targets. | France (2), Indonesia (2), Netherlands (1); 1 other listing in another country; 1 not stated | [ransomware.live](https://www.ransomware.live/id/VW5rbm93biAtIE5ldGhlcmxhbmRzQFZleHkgUmFuc29td2FyZQ) |
| X Corp | 7 listings | Dec 27 | Leak-site group recorded under this name; listed Nordstrom, Vizient, Transworld Systems and American Equity. | United States (6); 1 not stated | [ransomware.live](https://www.ransomware.live/id/VFJBTlNXT1JMRCBTWVNURU1TQFggQ29ycA) |
| Eclipse | 5 listings | Dec 24 | See linked listings. | United States (2), Netherlands (1), Germany (1); 1 other listing in another country | [ransomware.live](https://www.ransomware.live/id/UG9kdCBBbHBsYWluIEdyb3VwQEVjbGlwc2U) |
| INC Ransom | 5 listings | Dec 24, 25, 27 | See linked listings. | United States (3), Australia (1), South Korea (1) | [ransomware.live](https://www.ransomware.live/group/incransom) |
| Falcon | 4 listings | Dec 24, 28, 29 | See linked listings. | United States (3); 1 not stated | [ransomware.live](https://www.ransomware.live/id/Q29uZHVlbnQgSW5jb3Jwb3JhdGVkQEZhbGNvbg) |
| Majinahanashi | 4 listings | Dec 25 | See linked listings. | Germany (1), France (1), United States (1); 1 not stated | [ransomware.live](https://www.ransomware.live/id/UlcgRGllbnN0bGVpc3R1bmdzIEdyb3VwQE1hamluYWhhbmFzaGk) |
| Memory Hole | 4 listings | Dec 27 | See linked listings. | Italy (1), Brazil (1), Czech Republic (1); 1 other listing in another country | [ransomware.live](https://www.ransomware.live/id/c3R1ZGlvZ3JpZmZhbnRpLml0QE1lbW9yeSBIb2xl) |
| NullSet | 4 listings | Dec 30 | See linked listings. | United States (3), Australia (1) | [ransomware.live](https://www.ransomware.live/id/Ti5BLkIgQWNjb3VudGluZyBhbmQgVGF4IFNlcnZpY2VzQE51bGxTZXQ) |
| OBSOFT | 4 listings | Dec 24, 26, 29 | See linked listings. | South Korea (2), United States (2) | [ransomware.live](https://www.ransomware.live/id/Q29tcGFueSAjMTBAT0JTT0ZU) |
| Team13 | 4 listings | Dec 26 | See linked listings. | China (3), Hong Kong (1) | [ransomware.live](https://www.ransomware.live/id/Q2hlbVBhcnRuZXJAVGVhbTEz) |

Groups with three or fewer listings account for the remaining 71: Emperador (3), EXFS (3), Interlock (3), Kodot (3), Nitrogen (3), Sanguis (3), WhiteArmor (3), 2027 Dataleaks (2), Ammit (2), Anubis (2), Atlas (2), Climax Inc (2), Dark Project (2), Doommageddon (2), HYFLOCK (2), m3rx (2), MedusaLocker (2), Osiris (2), Paradox (2), RookLocker (2), Takahashi (2), Abyss (1), Alduin (1), blackout (1), BrainCipher (1), bravox (1), direwolf (1), everstake (1), Global Secret Group (1), insomnia (1), Ivy Glimmer (1), MetaEncryptor (1), Nothing (1), Orova (1), pear (1), RX00RX (1), Samurai (1), Shiba (1), SilentRansomGroup (1), Sub-Rosa (1), Syntax (1), TakeOver (1), The Cabal (1).

**Not counted:**

- **Artex operators (Orlando Health).** Orlando Health described its attack as an Artex attack; the operators were not named. Location: United States (Orlando, Florida). ([WBRC](https://www.wbrc.com/2026/12/29/orlando-health-aims-have-systems-back-online-by-thursday-morning-after-cyberattack/))
- **CaravanCrawler.** Group-IB reported on Dec 28 that this actor used autonomous AI agents in October to access 37 systems in Uzbekistan, one of which was a honeypot. Not counted here because the activity was in October. Location: Uzbekistan. ([The Record](https://therecord.media/ai-agents-hit-dozens-of-systems-uzbekistan))
- **Lazarus Group.** Researchers reported a rewritten BLINDINGCAN backdoor used by the North Korea-linked group against a machine in Japan in November. Location: Japan. ([The Hacker News](https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html))
- **Fake IT support operator (SynkLoader).** BleepingComputer reported an attacker who exfiltrated more than 43 GB from one organization in about 80 minutes after posing as IT support; the total number of affected organizations is unclear. Location: Not stated. ([BleepingComputer](https://www.bleepingcomputer.com/news/security/fake-it-support-hackers-moved-44-gb-of-data-to-the-cloud-in-80-minutes/))
- **Unattributed actors** behind Blackboard, Citrix, Ansible Galaxy, Wyoming, Phoenix Contact, Google, Dutch banks and other incidents in the overview. Location: Not stated. ([SecurityWeek](https://www.securityweek.com/citrix-cloud-service-hacked-via-known-apache-vulnerability/))

## Recommended actions

1. **Patch the exploited edge and web systems by Dec 31.** Apply SonicWall SMA1000, Six Apart Movable Type and Rocket Terminal Emulator fixes, or restrict access, before tomorrow's federal deadline. Patch GLPI, CAREL boss and Nu.Validator by Jan 1, and change weak built-in credentials on CAREL supervisors.
2. **Update PaperCut, Trellix HX and VMware vCenter.** Install PaperCut NG/MF 26.0.8 or 25.0.15 and keep print servers off the public internet; versions 24.x and earlier need to move to 26.0.8. Check these systems for signs of compromise before and after patching.
3. **Ask managed service providers about HaloPSA.** Confirm that any self-hosted HaloPSA is patched against Halo2Shell or offline, and review administrator accounts and API keys for unexpected changes.
4. **Revoke and replace exposed credentials.** If affected, rotate Citrix Endpoint Management secrets, including directory credentials, certificates and VPN and Wi-Fi passwords. Rotate Ansible Galaxy and GitHub tokens used with Galaxy, Ivanti integration credentials and Mistral Vibe secrets. Confirm old credentials are actually revoked at the issuing service.
5. **Check software dependencies.** Look for adalflow 1.1.5–1.1.13 and Anacron 2.3-46 through 2.3-53, pin verified Ansible collection versions until Red Hat completes its investigation, and verify Temurin downloads obtained on Dec 24 against the JDK files' own signatures.
6. **Prepare for vendor outages.** Use an alternative secure channel for messages normally sent through OpenText Zix. Clinics on AdvancedMD should check end-of-day processing for duplicates, and organizations using CSG Forte should reconcile payments as services return.
7. **Warn staff and customers about phishing.** Expect messages posing as breach notices or support requests tied to Oscar Health, NHG Health, Wyoming, Rogers and Vodafone. Verify payment changes and urgent IT-support requests through a known phone number.
8. **Keep holiday and New Year coverage staffed.** Several major intrusions occurred on Dec 24–26. Make sure on-call staff can apply the Dec 31–Jan 2 patches and respond to alerts during the New Year holiday.

## Sources and limits

- **Live checks (Dec 30, 2026, around 12:00 PM CST):** CISA KEV JSON feed, CISA advisories feed and CISA posts on X; ransomware.live full victims dataset; the ransomware.live and SOCRadar pages for the N0n claim against Oracle; and the linked news articles and official notices.
- **Cloud and service status:** AWS, Azure, Google Cloud, Oracle Cloud, Cloudflare, Akamai, GitHub, Cleo and OpenText, plus Ivanti, CSG, Forte, AdvancedMD, WellSky, FreshBooks and Mistral. No new major incident in the window was found for AWS, Azure, Google Cloud or Oracle Cloud; AWS still lists long-running Middle East events from March 2026. Cleo showed no recent incidents.
- **Vendor advisories:** Fortinet PSIRT, Palo Alto Networks, CrowdStrike and Cisco feeds, Microsoft security updates and the Zscaler blog. The Fortinet and Cisco feeds contained no entries dated in this window. Zscaler Trust and the alternate Zscaler, Fortinet and CrowdStrike status feeds did not return usable machine-readable incident data.
- **Scout and internal logs:** The newest available Scout sweep is from Dec 23, 2026 at 2:36 PM CST. Also used: the Internet Status digests for Dec 23, 24, 25, 28 and 29, the reported-items log and recent alerts.
- **Fetch and coverage limits:** The ransomware.live /v2/recentvictims API returned HTTP 404, so the full victims dataset was used. The Hacker News pages were not readable in full; its RSS summaries were used where cited. Rows marked "as of" a date rely on the earlier report. Incidents that started before Dec 16, including Omaha and Douglas County (Dec 13), are outside the 14-day window for the Ongoing events table.
