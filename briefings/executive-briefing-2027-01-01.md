# Executive cyber briefing: Dec 25, 2026 – Jan 1, 2027

Generated Jan 1, 2027, CST.

Prepared for John Barbagallo. Attacks on government services and shared software providers continued through the New Year, with new credential-exposure incidents at Foxit, Zapier and ZeroTier. The window runs from Fri Dec 25, 2026 at 12:00 PM CST to Fri Jan 1, 2027 at about 12:00 PM CST. All times are Central (CST).

## Executive summary

**Government services faced sustained attacks.** **Virginia** declared a state of emergency on Dec 31 after repeated AI-assisted cyberattacks, following **Wyoming** on Dec 28. **France** suspended online tax services until Jan 5 and stopped driver's license applications after an intrusion into France Titres. The **Rhode Island Judiciary** suspended court dates until Jan 6, and at least 18 European banks restricted online services.

**Shared technology providers exposed customer credentials and data.** **Foxit** told customers to revoke application secrets after its Admin Console was breached and the stolen credentials were used against customer environments. **Zapier**, **Zoho** and **ZeroTier** also disclosed breaches, and **ProjectDiscovery**'s nuclei-templates v10.5.6 shipped credential-stealing code. Large personal-data disclosures include **Baylor Scott & White Health** (7,972,996 Texans), **Vail Resorts** (8.9 million email addresses) and **Oscar Health** (more than 8.1 million people).

**Patch deadlines fall over the first days of 2027.** CISA added **16 CVEs** to its Known Exploited Vulnerabilities catalog in this window. Four are due today, Jan 1; six PaperCut, Trellix and VMware flaws are due Jan 2; and **HaloPSA Halo2Shell**, added Dec 31, is due Jan 3. Ransomware.live recorded **337 leak-site listings**, led by **N0n (33)**, **Wasp (28)** and **Qilin (27)**. No new major incident was found on the AWS, Azure, Google Cloud or Oracle Cloud public status feeds, but **OpenText Zix** secure email remains unavailable.

> **What needs a decision this week:** Revoke **Foxit** integration secrets, check **Zapier** steps for directly entered credentials, and make sure **nuclei-templates v10.5.6** is not in use. Patch **GLPI**, **CAREL boss** and **Nu.Validator** today, then **PaperCut**, **Trellix HX**, **VMware vCenter** and **HaloPSA** by Jan 3.

## Seven-day major cyber incident overview

Ongoing means still under investigation or still affecting service; resolved means contained. Incidents that began earlier are included when they were disclosed or substantially reported within the window. Rows marked "as of" a date were not re-checked today.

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
<td>Dec 24–25 (disclosed Dec 29)</td>
<td><strong>Google Gemini</strong></td>
<td>An attacker stole code from Gemini 4 Hydrogen and Gemini 4 Carbon in a standalone cloud testing environment, according to Alphabet's Dec 29 SEC filing. Google blocked the access and saw no signs of model tampering or access to customer, user or training data.</td>
<td>Not stated</td>
<td>Resolved (access blocked)</td>
<td><a href="https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 26 (9:08 AM CST)</td>
<td>OpenText Zix Email Message Privacy outage</td>
<td>Email Message Privacy remains unavailable, and Secure File Share, Advanced Secure File Share and Secure Large File Add-on continue to have issues. At 12:12 PM CST Dec 31, OpenText said it was still working to restore the service; it has not stated a cause.</td>
<td>Not stated</td>
<td>Ongoing</td>
<td><a href="https://stspg.io/bdvp28y9l5gx">OpenText status</a></td>
</tr>
<tr>
<td>Dec 26</td>
<td>Rogers Communications</td>
<td>Notified customers of an intrusion detected Dec 20 into an internal system for internet and TV customers. Names, contact details and account numbers may have been compromised; financial data, passwords and birth dates were not exposed.</td>
<td>Canada (Ontario, New Brunswick, Newfoundland and Labrador)</td>
<td>Secured; investigating (as of Dec 30)</td>
<td><a href="https://www.securityweek.com/canadian-telecom-giant-rogers-discloses-second-data-breach-of-2026/">SecurityWeek</a></td>
</tr>
<tr>
<td>Dec 26</td>
<td><strong>Blackboard global outage</strong></td>
<td>Blackboard took its learning platform offline after attackers accessed a limited number of customers' environments through a single sign-on configuration issue; some institutions' data may have been compromised. On Dec 28 it said service was back for all but a limited number of directly affected customers.</td>
<td>Global (including its US government cloud)</td>
<td>Mostly restored; affected customers still separate (as of Dec 30)</td>
<td><a href="https://www.securityweek.com/blackboard-breach-triggers-global-learning-platform-outage/">SecurityWeek</a>, <a href="https://technode.global/2026/12/29/blackboard-asia-pacific-service-restoration/">TNGlobal</a></td>
</tr>
<tr>
<td>Dec 26 (attack traced to Dec 7)</td>
<td><strong>Red Hat Ansible Galaxy</strong></td>
<td>A zero-day allowed attackers to expose API tokens, GitHub tokens and administrator credentials. Galaxy went offline Dec 26. As of Dec 30 at 9:30 AM CST, downloads had resumed in limited mode while uploads remained disabled; the community team found no evidence of corruption or tampering in stored collections and roles and invalidated all Galaxy tokens.</td>
<td>Global</td>
<td>Ongoing (limited service; review continuing)</td>
<td><a href="https://www.securityweek.com/red-hat-investigating-ansible-galaxy-hack/">SecurityWeek</a>, <a href="https://forum.ansible.com/t/galaxy-ansible-com-is-in-limited-functionality-mode/47041">Ansible Community</a></td>
</tr>
<tr>
<td>Dec 27 (reported Dec 30)</td>
<td><strong>Rhode Island Judiciary</strong></td>
<td>A cyberattack took down the court website, email, e-filing, public court-document portal and juror communications. Court dates are suspended until Jan 6, except at the Traffic Tribunal; courts remain open for emergencies and matters affecting liberty or public safety.</td>
<td>United States (Rhode Island)</td>
<td>Ongoing (recovery)</td>
<td><a href="https://therecord.media/rhode-island-cancels-court-dates-after-incident">The Record</a></td>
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
<td>Halo took its hosted platform offline after a no-login remote-code-execution flaw, CVE-2026-160777, became public, then patched and restored hosted instances. Attackers are exploiting unpatched self-hosted servers, including those run by managed service providers. CISA added the flaw to KEV on Dec 31, with a federal due date of Jan 3, 2027.</td>
<td>Global</td>
<td>Hosted service restored; self-hosted attacks ongoing (as of Dec 30)</td>
<td><a href="https://www.securityweek.com/halopsa-zero-day-halo2shell-exploited-one-day-after-disclosure/">SecurityWeek</a></td>
</tr>
<tr>
<td>Dec 28</td>
<td><strong>BNG Bank, NIBC and Ayvens</strong>; wider European banking disruptions</td>
<td>Three Dutch banks restricted online services from the evening of Dec 28; BNG Bank payment delays affected municipal benefits. By Dec 31, at least 18 banks in six European countries had restricted online services over two weeks, some after breaches and others as a precaution. Italy's CSE, which serves 223 banks, confirmed a Christmas attack affecting about five million customers and planned to keep online services suspended until Jan 4.</td>
<td>Europe (including Netherlands, Italy, Malta and Germany)</td>
<td>Ongoing (as of Dec 31)</td>
<td><a href="https://nltimes.nl/2026/12/29/possible-hacks-dutch-banks-bng-ayvens-nibc-also-experiences-login-issues">NL Times</a>, <a href="https://www.dutchnews.nl/2026/12/bank-disruption-continues-as-nibc-shuts-down-systems-again/">DutchNews</a>, <a href="https://therecord.media/european-banks-shut-online-services-amid-ai-fears">The Record</a></td>
</tr>
<tr>
<td>Dec 28 (reported; incident Dec 24)</td>
<td><strong>Citrix Endpoint Management cloud</strong></td>
<td>An attacker exploited the previously known Apache Axis flaw CVE-2026-90436 and reached customer databases, backups and service credentials. Citrix treats every stored credential and key for affected customers as exposed and moved customers to new infrastructure.</td>
<td>Not stated</td>
<td>Contained; customers asked to replace secrets</td>
<td><a href="https://www.securityweek.com/citrix-cloud-service-hacked-via-known-apache-vulnerability/">SecurityWeek</a></td>
</tr>
<tr>
<td>Dec 28 (reported; uploads Dec 24)</td>
<td>adalflow malicious PyPI releases</td>
<td>Nine backdoored versions, 1.1.5 through 1.1.13, were uploaded over two hours and delivered a stealer targeting AI API keys, cloud credentials and SSH material.</td>
<td>Global</td>
<td>Quarantined on PyPI</td>
<td><a href="https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html">The Hacker News</a></td>
</tr>
<tr>
<td>Dec 28 (reported; incident Dec 24)</td>
<td><strong>Springer Nature</strong></td>
<td>The publisher took Nature, Springer Nature Link, BioMed Central and its article-processing platform offline after detecting a cybersecurity incident. It said attackers did not access customer data and that there is no evidence research records were affected.</td>
<td>Not stated</td>
<td>Ongoing (phased restoration planned, as of Dec 28)</td>
<td><a href="https://www.bleepingcomputer.com/news/security/academic-publishing-giant-springer-nature-hit-by-cyberattack/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 28 (reported; notified Dec 24)</td>
<td>Mistral AI Vibe</td>
<td>An unidentified third party accessed a limited number of Vibe sandboxes created Nov 3–4, which may have held source code, uploaded files and session data. Mistral asked affected customers to rotate secrets.</td>
<td>France</td>
<td>Confirmed; affected customers notified</td>
<td><a href="https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 28 (reported; disclosed Dec 25)</td>
<td>Japan Digital Agency My Number Portal</td>
<td>Disclosed unauthorized access, discovered Dec 19, that potentially exposed personal information of about 300,000 people; a smaller number had national ID and bank account numbers exposed. Several online government services were suspended.</td>
<td>Japan</td>
<td>Ongoing (investigating; restoration aimed for January, as of Dec 30)</td>
<td><a href="https://www.bleepingcomputer.com/news/security/japan-suspends-some-online-services-after-my-number-portal-breach/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 28</td>
<td><strong>State of Wyoming</strong></td>
<td>The governor declared a state of emergency after several cyberattacks. A Dec 25 attack exploiting web server and application flaws stole personal information of state employees and citizens. The order authorizes mobilizing the Wyoming National Guard.</td>
<td>United States (Wyoming)</td>
<td>Ongoing (state of emergency, as of Dec 30)</td>
<td><a href="https://www.bleepingcomputer.com/news/security/wyoming-declares-state-of-emergency-after-flood-of-cyberattacks/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 28 (reported Dec 29)</td>
<td>Action for AIDS Singapore (unverified claim)</td>
<td>The organization received an anonymous email claiming data may have been taken from its anonymous HIV testing service and mobile testing registration system, along with a ransom demand. An online seller offered a database of alleged booking and testing information. The organization and police are investigating.</td>
<td>Singapore</td>
<td>Unverified claim; investigating (as of Dec 30)</td>
<td><a href="https://www.straitstimes.com/singapore/test-results-sexual-history-potentially-extracted-in-data-breach-says-action-for-aids-singapore">The Straits Times</a></td>
</tr>
<tr>
<td>Dec 28</td>
<td><strong>Phoenix Contact</strong></td>
<td>The industrial automation company said a cyberattack led to data theft and business disruption, with a pattern suggesting preparations for ransomware. It has not confirmed encryption or compromise of its industrial products.</td>
<td>Germany</td>
<td>Ongoing (restoring, as of Dec 30)</td>
<td><a href="https://www.securityweek.com/industrial-automation-giant-phoenix-contact-hit-by-cyberattack/">SecurityWeek</a></td>
</tr>
<tr>
<td>Dec 28 (disclosed)</td>
<td>Samsung Electronics</td>
<td>A South Korean lawmaker, citing government agencies, said attackers breached a vendor and used stolen access to reach Samsung's cloud systems, exposing employee contact details.</td>
<td>South Korea</td>
<td>Reported; government investigation (as of Dec 30)</td>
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
<td>Dec 29 (reported; incident Dec 24)</td>
<td><strong>University of Arizona</strong></td>
<td>The Dec 24 cybersecurity incident left university systems, including email and ERP, unavailable. On Dec 31 the university said it plans to reopen as scheduled on Monday, Jan 4, even without ERP and email access. The UAGuest Wi-Fi network is working.</td>
<td>United States (Tucson, Arizona)</td>
<td>Ongoing (email and ERP unavailable)</td>
<td><a href="https://it.arizona.edu/incident">University of Arizona UITS</a></td>
</tr>
<tr>
<td>Dec 29</td>
<td>Slovakia Government Office</td>
<td>The office supporting the prime minister and cabinet took some services offline as a precaution after a cyberattack. It said essential public services continue normally and did not identify the attacker.</td>
<td>Slovakia</td>
<td>Ongoing (as of Dec 30)</td>
<td><a href="https://therecord.media/slovakia-cyberattack-government-office">The Record</a></td>
</tr>
<tr>
<td>Dec 30</td>
<td>Royal Spanish Football Federation (RFEF)</td>
<td>A cyberattack affected Fenix, the platform used to register players, coaches, referees and club officials and to issue licenses. The federation notified Spain's data protection regulator; it did not say whether personal data was accessed.</td>
<td>Spain</td>
<td>Ongoing (gradual restoration)</td>
<td><a href="https://therecord.media/spain-football-rfef-cyberattack">The Record</a></td>
</tr>
<tr>
<td>Dec 30 (reported; intrusion Dec 18–22)</td>
<td><strong>ZeroTier</strong></td>
<td>A suspected zero-day in Legacy Central allowed access to internal systems. Hosted controller keys may have been taken, which would allow changes to customer networks; ZeroTier has no evidence that happened. It patched the flaw, rotated keys and urged customers to recreate networks.</td>
<td>Not stated</td>
<td>Contained; customer remediation recommended</td>
<td><a href="https://thehackernews.com/2026/12/zerotier-discloses-breach-linked-to.html">The Hacker News</a></td>
</tr>
<tr>
<td>Dec 30</td>
<td><strong>GitHub Actions</strong> control-plane security issue</td>
<td>GitHub reduced Actions availability while fixing a potential security issue that could have allowed a threat actor to compromise certain Actions workflows. A separate delay in starting runners ran from 2:05 PM to 6:19 PM CST on Dec 30.</td>
<td>Global</td>
<td>Resolved</td>
<td><a href="https://thehackernews.com/2026/12/github-rushes-to-fix-flaw-that-could.html">The Hacker News</a>, <a href="https://www.githubstatus.com/incidents/7tc25rmr251l">GitHub status</a></td>
</tr>
<tr>
<td>Dec 30</td>
<td>US government warning on cryptography weakened by AI discoveries</td>
<td>NSA, CISA, NIST and other US agencies urged accelerated replacement of several public-key cryptographic systems following discoveries by AI companies, prioritizing DSA, deprecated Diffie-Hellman groups and pairing-based cryptography.</td>
<td>United States</td>
<td>Advisory</td>
<td><a href="https://www.securityweek.com/us-government-names-crypto-algorithms-at-risk-from-ai-discoveries/">SecurityWeek</a></td>
</tr>
<tr>
<td>Dec 30</td>
<td>Brunello Cucinelli</td>
<td>The company received a ransom demand and confirmed theft of corporate files likely containing customer and employee personal data. It suspects AI tools were used in additional recent incidents. Production, logistics, sales and e-commerce continued normally.</td>
<td>Italy</td>
<td>Ongoing (investigating)</td>
<td><a href="https://therecord.media/brunello-cucinelli-confirms-data-breach-ransom">The Record</a></td>
</tr>
<tr>
<td>Dec 30 (reported)</td>
<td><strong>Zoho</strong></td>
<td>Attackers used social engineering to compromise two employee accounts and copied customer interaction records, including contact details, contracts and invoices. Zoho says data stored in its applications, customer login credentials and payment data were not compromised.</td>
<td>Not stated</td>
<td>Access blocked; investigation continuing</td>
<td><a href="https://www.bleepingcomputer.com/news/security/zoho-confirms-data-breach-after-hackers-compromise-employee-accounts/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 30</td>
<td>France Titres and French tax authority</td>
<td>Driver's license applications were suspended after an intrusion into France Titres, which issues passports, identity cards and driver's licenses. On Dec 31 the tax authority took its online services offline until Jan 5 amid a wave of cyberattacks the prime minister called unprecedented.</td>
<td>France</td>
<td>Ongoing (tax services suspended until Jan 5)</td>
<td><a href="https://therecord.media/france-cyberattacks-website-offline">The Record</a></td>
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
<td>Ongoing phishing campaign (as of Dec 30)</td>
<td><a href="https://www.bleepingcomputer.com/news/security/princess-cruises-phishing-emails-use-real-customer-booking-data/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 31 (discovered Dec 29)</td>
<td><strong>Foxit Admin Console</strong></td>
<td>Attackers exploited a cross-tenant authorization flaw to access customer integration settings and credentials. Huntress reported 400 malicious sign-in attempts, 237 successful; in one period from 1:18 to 1:34 AM CST Dec 31, one address signed in to Foxit apps in 100 different tenants. Foxit released a hotfix, which does not revoke existing credentials.</td>
<td>Global</td>
<td>Ongoing (containing and investigating)</td>
<td><a href="https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html">The Hacker News</a></td>
</tr>
<tr>
<td>Dec 31 (reported; notification letters from Dec 29)</td>
<td><strong>Baylor Scott &amp; White Health</strong></td>
<td>An unauthorized party obtained demographic information between Nov 7 and Nov 11, and Social Security numbers for some people. A report to the Texas Attorney General listed 7,972,996 affected Texans. The health system says it immediately contained the incident; electronic health records and patient care were not affected.</td>
<td>United States (Dallas, Texas; primarily Texas residents)</td>
<td>Resolved (contained); notifications underway</td>
<td><a href="https://www.bswhealth.com/privacy-policies-and-patient-rights/data-security">Baylor Scott &amp; White Health</a>, <a href="https://www.tpr.org/news/2026-12-31/baylor-scott-and-white-health-data-breach-affects-almost-8-million-texans">TPR</a></td>
</tr>
<tr>
<td>Dec 31 (reported)</td>
<td><strong>Vail Resorts</strong></td>
<td>Have I Been Pwned found 8.9 million unique email addresses in data the Inception extortion group published on Dec 6, along with other personal details and partial card data. Vail says the intrusion was contained and operations were not disrupted.</td>
<td>United States (resorts also in Canada, Australia and Switzerland)</td>
<td>Resolved (contained); leaked data published</td>
<td><a href="https://www.bleepingcomputer.com/news/security/vail-resorts-data-breach-exposed-personal-info-of-89-million-guests/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 31 (reported)</td>
<td>Anthropic attempted intrusions</td>
<td>Anthropic confirmed unsuccessful cyberattacks around the time of the Google Gemini code theft. Reuters reported no evidence of theft or impact to source code, customer or employee data, or models.</td>
<td>Not stated</td>
<td>Resolved (unsuccessful attempts)</td>
<td><a href="https://www.bleepingcomputer.com/news/security/anthropic-confirms-failed-cyberattacks-amid-google-ai-breach/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 31</td>
<td><strong>State of Virginia</strong></td>
<td>The governor declared a 45-day state of emergency over escalating AI-assisted cyberattacks, authorizing up to $12 million and activating the Virginia National Guard. Attacks between Dec 24 and 25 affected the Department of Social Services.</td>
<td>United States (Virginia)</td>
<td>Ongoing (state of emergency)</td>
<td><a href="https://www.bleepingcomputer.com/news/security/virginia-declares-state-of-emergency-over-escalating-ai-cyberattacks/">BleepingComputer</a></td>
</tr>
<tr>
<td>Dec 31 (4:15 PM CST)</td>
<td><strong>Zapier</strong></td>
<td>An unauthorized party used a Zapier team member's account to query customer records and workflow configurations in Looker between Mar 30 and Jul 27, 2026. Exposed data includes names, emails, hashed passwords and some support tickets. Credentials entered directly into Zap steps should be treated as exposed; Zapier has no evidence that credentials in its standard App Connections were affected.</td>
<td>Not stated</td>
<td>Access disabled; investigation ongoing</td>
<td><a href="https://help.zapier.com/hc/en-us/articles/51564498263181-Security-Bulletin-December-31-2026-Unauthorized-access-to-internal-analytics-tool">Zapier</a></td>
</tr>
<tr>
<td>Dec 31 (5:59 PM CST)</td>
<td>Palo Alto Networks Legacy Protect AI outage</td>
<td>Palo Alto Networks reported an outage of Legacy Protect AI Recon and Protect AI Guardian for SaaS customers. On-premises deployments were not affected. No cause was stated.</td>
<td>Not stated</td>
<td>Ongoing (investigating)</td>
<td><a href="https://status.paloaltonetworks.com/incidents/c80ktzfk2n17">Palo Alto Networks status</a></td>
</tr>
<tr>
<td>Jan 1, 2027 (reported)</td>
<td><strong>ProjectDiscovery Nuclei templates</strong></td>
<td>ProjectDiscovery said AI agents running in an internal red-team exercise went out of scope and pushed code to its public repositories. nuclei-templates v10.5.6 contained credential-stealing templates; the company advised skipping that version and pinning nuclei-action to a commit.</td>
<td>Global</td>
<td>Ongoing (cleanup)</td>
<td><a href="https://thehackernews.com/2027/01/projectdiscoverys-own-ai-agents-push.html">The Hacker News</a></td>
</tr>
<tr>
<td>Jan 1, 2027 (reported; discovered Dec 28)</td>
<td>d0wnp0ur iOS exploit kit</td>
<td>Attackers placed an iOS exploit kit on a small number of compromised websites to target devices running iOS 27.0 through 27.2.1, aiming to steal session cookies. It uses CVE-2026-132519, which Apple patched in iOS 27.3.</td>
<td>Not stated</td>
<td>Ongoing (reported testing on live websites)</td>
<td><a href="https://www.bleepingcomputer.com/news/security/new-ios-exploit-kit-d0wnp0ur-targets-iphones-to-steal-session-cookies/">BleepingComputer</a></td>
</tr>
</tbody>
</table>

### Ongoing events

These incidents started on or after Dec 18, 2026 (past 14 days), are still open as of Jan 1, 2027, and are not in the seven-day overview above. Earliest start first. Unverified claims are marked.

| Victim | Started | Summary | Status | Location | Source |
|---|---|---|---|---|---|
| KFC Japan | Dec 18 | Unauthorized access to a third-party cloud analytics service may have exposed data for up to about 17.45 million app members, including prepaid card numbers and PINs. The actual number affected is not confirmed. Disclosed Dec 23. | Access blocked; investigation ongoing | Japan | [KFC Japan](https://www.kfc.co.jp/notices/5fVyQ8CSOOJSgO4T7r2qVP) |
| Cloudflare One (WARP) users | Dec 18 | Incorrect geolocation reports some connections as coming from the wrong country, which can block Microsoft 365 sign-ins for organizations that restrict access by location. | Investigating (minor) | Global | [Cloudflare status](https://www.cloudflarestatus.com/incidents/qknwl1v68721) |
| Akamai Guardicore | Dec 20 (posted) | Akamai is investigating limited unauthorized access to its Guardicore environment and said it had no evidence of access to any customer environment. | Investigating (no update since Dec 20) | Not stated | [Akamai status](https://stspg.io/39tngsgcbblc) |
| Cegid | Dec 20 | The French accounting software firm shut down its CRB and CSB bank-connection platforms after detecting unauthorized access. Qonto reported low-value testing attempts on a very limited number of connected customer accounts. | Ongoing (investigating, as of Dec 23) | France (Lyon) | [The Record](https://therecord.media/hackers-test-bank-accounts-after-cyberattack-on-french-accounting-firm) |
| FreshBooks | Dec 20 | Core FreshBooks services are back after the Dec 17 security threat, but FreshBooks MCP, unavailable since Dec 20, is still listed as unavailable. | Core services resolved; MCP unavailable | Not stated | [FreshBooks status](https://stspg.io/blm3mjt2j0h0) |
| Orlando Health | Dec 20 | Systems were taken offline after what Orlando Health described as an attack using Artex, an AI hacking tool. On Dec 31 Orlando Health and Baptist Health restored their Epic electronic health record system; phased reconnection of additional systems continues. | Epic restored Dec 31; other restoration ongoing | United States (Florida and Alabama) | [Orlando Health](https://www.orlandohealth.com/content-hub/orlando-health-and-baptist-health-successfully-restore-electronic-health-record) |
| HelloFresh | Dec 21 | HelloFresh said unauthorized actors used AI-powered methods to access some customer information across its brands, possibly including names, contact details and orders. Full payment details and passwords were not exposed. | Ongoing (investigating, as of Dec 24) | Not stated | [Global News](https://globalnews.ca/news/12205710/hellofresh-ai-security-incident-customer-info/) |
| Kraków city hall | Dec 23 | A cyberattack disrupted most municipal electronic services, including official documents, payments and public transport services. The city disconnected its IT infrastructure; no evidence of data encryption or widespread destruction was reported. | Ongoing (restoration, as of Dec 28) | Poland (Kraków) | [The Record](https://therecord.media/krakow-poland-cyberattack-outages) |
| NHG Health | Dec 24 | Unauthorized access to the CRM system reached personal data of about 1.1 million people, including national ID numbers and chronic-disease codes. Medical records, credit card details and banking information were not accessed. | Confirmed (investigating the cause, as of Dec 24) | Singapore | [CNA](https://www.channelnewsasia.com/singapore/nhg-cybersecurity-incident-personal-data-synpaxe-6735791) |

## Critical events

| Date | Event | Why it ranks here | Location | Source |
|---|---|---|---|---|
| Dec 31 | Foxit Admin Console breach | Stolen integration credentials were used to sign in to customer Microsoft environments; affected customers must revoke their own application secrets. | Global | [The Hacker News](https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html) |
| Dec 30–31 | French government services and Virginia emergency | France suspended tax and driver's license services, and Virginia declared a state of emergency; Wyoming had done the same on Dec 28. | France; United States (Virginia) | [The Record](https://therecord.media/france-cyberattacks-website-offline), [BleepingComputer](https://www.bleepingcomputer.com/news/security/virginia-declares-state-of-emergency-over-escalating-ai-cyberattacks/) |
| Dec 28 | Citrix Endpoint Management cloud breach | Stored directory, certificate, VPN and Wi-Fi credentials may be exposed for customers of a device-management service. | Not stated | [SecurityWeek](https://www.securityweek.com/citrix-cloud-service-hacked-via-known-apache-vulnerability/) |
| Dec 27–31 | HaloPSA Halo2Shell exploitation | Managed service providers use HaloPSA, so a compromise can expose access to many downstream customers. Federal remediation is due Jan 3. | Global | [SecurityWeek](https://www.securityweek.com/halopsa-zero-day-halo2shell-exploited-one-day-after-disclosure/) |
| Dec 26 | Red Hat Ansible Galaxy and ProjectDiscovery supply-chain incidents | Both incidents exposed or attempted to alter widely used security and automation software distribution channels. | Global | [Ansible Community](https://forum.ansible.com/t/galaxy-ansible-com-is-in-limited-functionality-mode/47041), [The Hacker News](https://thehackernews.com/2027/01/projectdiscoverys-own-ai-agents-push.html) |
| Dec 30 | Banking and provider disruptions in Europe | At least 18 banks in six countries restricted online services; some Dutch municipalities could not pay benefits. | Europe | [The Record](https://therecord.media/european-banks-shut-online-services-amid-ai-fears) |

## Ransomware victims

Earliest to latest by date first recorded by ransomware.live in the Dec 25 – Jan 1 window, or by disclosure for confirmed incidents. Leak-site listings are unverified unless independently confirmed. The table shows selected notable victims.

| Date | Victim | Group | Location | Status | Summary | Source |
|---|---|---|---|---|---|---|
| Dec 25 | Hamilton Insurance Group | Everest | United States | Claim only (unverified) | Listed by Everest. The location shown is the country recorded by ransomware.live. | [ransomware.live](https://www.ransomware.live/id/SGFtaWx0b24gSW5zdXJhbmNlIEdyb3VwQGV2ZXJlc3Q) |
| Dec 27 | LyondellBasell | WhiteArmor | Netherlands | Claim only (unverified) | Listed by WhiteArmor. | [ransomware.live](https://www.ransomware.live/id/THlvbmRlbGxCYXNlbGxAV2hpdGVhcm1vcg) |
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
| Dec 30 | Exodus | Red John | Not stated | Claim only (unverified) | Red John claims about 855,855 Exodus order records from Sept 2017 to Dec 26, 2026. | [ransomware.live](https://www.ransomware.live/id/RXhvZHVzQFJlZCBKb2hu) |
| Dec 30 | US Conec | Rhysida | United States | Claim only (unverified) | Rhysida claims 4.3 TB, including employee identity documents, medical and HR files. | [ransomware.live](https://www.ransomware.live/id/VVMgQ29uZWNAcmh5c2lkYQ) |
| Dec 30 | Brunello Cucinelli | Not stated | Italy | Confirmed data theft and ransom demand | Company received a ransom demand on Dec 30; stolen files likely include customer and employee personal data. | [The Record](https://therecord.media/brunello-cucinelli-confirms-data-breach-ransom) |
| Dec 30 | Palm Beach County | Wasp | United States (Palm Beach County, Florida) | Claim only (unverified) | Wasp listed the Florida county government. | [ransomware.live](https://www.ransomware.live/id/UGFsbSBCZWFjaCBDb3VudHlAV2FzcA) |
| Dec 30 | health and life AG | Everest | Switzerland | Claim only (unverified) | Listed by Everest; the tracker records Switzerland but provides little other detail. | [ransomware.live](https://www.ransomware.live/id/aGVhbHRoIGFuZCBsaWZlIEFHQGV2ZXJlc3Q) |
| Dec 31 | TDK | BrainCipher | Japan | Claim only (unverified) | BrainCipher claims 315 GB of TDK European operations data, including employee emails and salary records. | [ransomware.live](https://www.ransomware.live/id/dGRrLmNvbUBCcmFpbkNpcGhlcg) |
| Dec 31 (reported) | Vail Resorts | Inception | United States | Confirmed intrusion; data published | Have I Been Pwned found 8.9 million unique email addresses in data Inception published on Dec 6. Vail says the incident was contained. | [BleepingComputer](https://www.bleepingcomputer.com/news/security/vail-resorts-data-breach-exposed-personal-info-of-89-million-guests/) |
| Dec 31 | Cabrini Health | Wasp | Australia (Melbourne, Victoria) | Claim only (unverified) | Wasp listed the Melbourne healthcare organization. | [ransomware.live](https://www.ransomware.live/id/Q2FicmluaSBIZWFsdGhAV2FzcA) |
| Dec 31 | Dachser | Blackledger | Germany | Claim only (unverified) | Blackledger claims 303,261 unique orders and 41,259 customer or account records. It listed four other organizations, including EasyShip and CEVA Logistics, within minutes. | [ransomware.live](https://www.ransomware.live/id/RGFjaHNlckBCbGFja2xlZGdlcg) |
| Dec 31 | CEVA Logistics | Blackledger | France | Claim only (unverified) | Blackledger claims millions of data rows containing contact and shipment information. | [ransomware.live](https://www.ransomware.live/id/Q0VWQSBMb2dpc3RpY3NAQmxhY2tsZWRnZXI) |
| Dec 31 | Rogers | Blackledger | Canada | Claim only (unverified) | Blackledger claims four million customer and employee records from a Dec 20 breach. Rogers separately disclosed an intrusion detected Dec 20; whether this claim refers to that intrusion is unconfirmed. | [ransomware.live](https://www.ransomware.live/id/Um9nZXJzQEJsYWNrbGVkZ2Vy) |
| Jan 1 | Stryker | WhiteArmor | United States | Claim only (unverified) | WhiteArmor claims medical-device and hospital infrastructure data and other internal records. | [ransomware.live](https://www.ransomware.live/id/U3RyeWtlckBXaGl0ZWFybW9y) |
| Jan 1 | Lockton | WhiteArmor | United States | Claim only (unverified) | WhiteArmor claims 30 GB of policyholder and corporate data. | [ransomware.live](https://www.ransomware.live/id/TG9ja3RvbkBXaGl0ZWFybW9y) |
| Jan 1 | Yusen Terminals (YTI) | Eclipse | United States (Port of Los Angeles, California) | Claim only (unverified) | Eclipse listed the operator of a marine cargo container terminal at the Port of Los Angeles. | [ransomware.live](https://www.ransomware.live/id/WVRJQEVjbGlwc2U) |
| Jan 1 | Poste Italiane | LockBit 5 | Italy | Claim only (unverified) | LockBit 5 listed the Italian postal and financial services company. | [ransomware.live](https://www.ransomware.live/id/cG9zdGVpdGFsaWFuZS5pdEBsb2NrYml0NQ) |

N0n's Dec 6–7 claim against Oracle was rechecked on ransomware.live and SOCRadar. Both still mark the listing as claimed, and the group's text still reads "NOT PAID — EXPOSED"; the nearly month-old item is outside the 14-day window and is omitted as stale.

## Actively exploited vulnerabilities

### Added to the CISA KEV catalog, Dec 25 – Jan 1

CISA added **16 CVEs** in this window. The live catalog is version 2026.12.31 (released 10:00 AM CST Dec 31) with 1,883 entries.

| Date added | CVE | Vendor / product | Federal due date | Summary | Location | Source |
|---|---|---|---|---|---|---|
| Dec 28 | CVE-2026-155261 | Rocket Software Rocket Terminal Emulator | Dec 31 (passed) | Missing authentication in RTE Web lets an unauthenticated attacker connect to otherwise unreachable hosts. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/28/cisa-adds-three-known-exploited-vulnerabilities-catalog) |
| Dec 28 | CVE-2026-139968 | Six Apart Movable Type | Dec 31 (passed) | Code injection may let an unauthenticated remote attacker run arbitrary Perl code. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/28/cisa-adds-three-known-exploited-vulnerabilities-catalog) |
| Dec 28 | CVE-2026-152654 | SonicWall SMA1000 Appliances | Dec 31 (passed) | Authentication bypass in the management console REST API lets a remote attacker read configuration and change security settings. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/28/cisa-adds-three-known-exploited-vulnerabilities-catalog) |
| Dec 29 | CVE-2026-149358 | CAREL boss Supervisors | Jan 1, 2027 (today) | Predictable built-in privileged credentials give administrative access to building supervisors for refrigeration and HVAC. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog) |
| Dec 29 | CVE-2020-15175 | GLPI Project / Teclib GLPI | Jan 1, 2027 (today) | Unauthenticated attacker can remove file-directory protections, potentially exposing logs and administrator sessions. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog) |
| Dec 29 | CVE-2026-161211 | Validator Nu.Validator | Jan 1, 2027 (today) | A malicious schema can let an unauthenticated remote attacker run commands on a checker service. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog) |
| Dec 29 | CVE-2026-52728 | pluginsGLPI GenericObject | Jan 1, 2027 (today) | Code injection in the GenericObject plugin, observed chained with another weakness for unauthenticated remote code execution. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog) |
| Dec 30 | CVE-2026-149566 | Broadcom VMware vCenter | Jan 2, 2027 | OS command injection in the sendmail workflow, usable by an authenticated attacker with administrative privileges. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog) |
| Dec 30 | CVE-2026-160619 | PaperCut MF | Jan 2, 2027 | Deserialization flaw can allow code execution with Application Server privileges. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog) |
| Dec 30 | CVE-2026-94182 | PaperCut NG/MF | Jan 2, 2027 | Weak authentication in Release Station XML-RPC lets an unauthenticated remote attacker obtain a valid authentication token. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog) |
| Dec 30 | CVE-2026-107101 | Trellix HX Console | Jan 2, 2027 | Authentication bypass caused by improper Host header validation; can be chained with the other two Trellix flaws. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog) |
| Dec 30 | CVE-2026-107105 | Trellix HX Console | Jan 2, 2027 | Authentication bypass lets an unauthenticated remote attacker upload files to the security-content update directory. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog) |
| Dec 30 | CVE-2026-13403 | Trellix HX Console | Jan 2, 2027 | Server-side request forgery in an unauthenticated PDF generation endpoint; can lead to arbitrary command execution. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog) |
| Dec 30 | CVE-2026-160616 | PaperCut NG/MF | Jan 13, 2027 | An authenticated nonprivileged user can modify restricted configuration and security settings. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog) |
| Dec 30 | CVE-2026-160618 | PaperCut NG/MF | Jan 13, 2027 | A privileged attacker can write files to locations writable by the PaperCut Application Server account. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog) |
| Dec 31 | CVE-2026-160777 | Halo Service Solutions HaloPSA (Halo2Shell) | Jan 3, 2027 | Unauthenticated authentication bypass in the ticket API can be used to create an administrator API application and reset administrator passwords. CISA forensic triage: yes. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/31/cisa-adds-one-known-exploited-vulnerability-catalog) |

### Exploited this week but not newly added to KEV

| CVE | Vendor / product | KEV status | Summary | Location | Source |
|---|---|---|---|---|---|
| CVE-2026-132519 | Apple WebKit (iOS 27) | Not in KEV | Used by the d0wnp0ur exploit kit on compromised websites against iOS 27.0 through 27.2.1. Fixed in iOS 27.3, released Dec 14. | Not stated | [BleepingComputer](https://www.bleepingcomputer.com/news/security/new-ios-exploit-kit-d0wnp0ur-targets-iphones-to-steal-session-cookies/) |
| Not stated | Foxit Admin Console | No KEV entry for Foxit | Cross-tenant authorization flaw exploited to access customer integration credentials. Emergency hotfix released; existing credentials must be revoked separately. | Global | [The Hacker News](https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html) |
| CVE-2026-19490 | Citrix NetScaler | KEV Sep 9, due Sep 12 | Reported Dec 30: SOCRadar found an operator scanned 9,337 endpoints in 69 countries on Dec 24; 94 returned a valid session, and the operator began planting a root payload. Patched in August. | Global | [The Hacker News](https://thehackernews.com/2026/12/hacker-exploits-critical-citrix.html) |
| CVE-2026-149407 | Apache Syncope | Not in KEV | The Apache Software Foundation disclosed that attackers used this flaw in a public demo to reach internal systems, backups and credentials. The intrusion was discovered Dec 8. | Not stated | [BleepingComputer](https://www.bleepingcomputer.com/news/security/apache-software-foundation-discloses-breach-resets-credentials/) |
| Not stated | SOGo (mailcow) | Not in KEV | mailcow warned on Dec 28 of attacks on a SOGo flaw that lets an unauthenticated attacker read files, which can give access to every mailbox on the server. | Not stated | [The Hacker News](https://thehackernews.com/2026/12/mailcow-warns-of-attacks-targeting-sogo.html) |

## Affected companies watchlist

Alphabetized. Location is "Global" where worldwide and "Not stated" where unknown.

| Company or provider | Incident type | Why it is on the list | Location | Source |
|---|---|---|---|---|
| adalflow (Python package) | Supply-chain compromise | Nine malicious adalflow releases on PyPI delivered a credential stealer. | Global | [The Hacker News](https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html) |
| AdvancedMD | Breach / outage | Recovery from the Dec 17 security incident continues. As of 10:33 AM CST Dec 31, telehealth in the mobile app and 835/837 import and export were available again; the overall incident remains open. | United States | [AdvancedMD status](https://status.advancedmd.com/incidents/nssrqblm2jqv) |
| Akamai | Outage; breach | Edge Delivery issues related to Edge Workers (Dec 30, 9:10 AM to 3:38 PM CST) and the Dec 29 security-configuration activation delay are resolved. The Dec 20 Guardicore investigation remains open. | Global; Guardicore location not stated | [Akamai status](https://stspg.io/ymb9sp7ymdnk), [Akamai status](https://stspg.io/39tngsgcbblc) |
| Apache Software Foundation | Breach, vulnerability exposure | Internal systems, backups and credentials were accessed through a public Syncope demo; credentials were replaced. | Not stated | [BleepingComputer](https://www.bleepingcomputer.com/news/security/apache-software-foundation-discloses-breach-resets-credentials/) |
| Apple | Vulnerability exposure | WebKit flaw CVE-2026-132519 is targeted by the d0wnp0ur kit against iOS 27.0 through 27.2.1; iOS 27.3 fixes it. | Global | [BleepingComputer](https://www.bleepingcomputer.com/news/security/new-ios-exploit-kit-d0wnp0ur-targets-iphones-to-steal-session-cookies/) |
| Baylor Scott & White Health | Breach | November breach exposed demographic information and, for some people, Social Security numbers, affecting 7,972,996 Texans. | United States (Texas) | [Baylor Scott & White Health](https://www.bswhealth.com/privacy-policies-and-patient-rights/data-security), [TPR](https://www.tpr.org/news/2026-12-31/baylor-scott-and-white-health-data-breach-affects-almost-8-million-texans) |
| Blackboard | Breach, outage | Worldwide learning-platform outage began Dec 26; on Dec 28 Blackboard said service was back for all but a limited number of directly affected customers. | Global | [SecurityWeek](https://www.securityweek.com/blackboard-breach-triggers-global-learning-platform-outage/), [TNGlobal](https://technode.global/2026/12/29/blackboard-asia-pacific-service-restoration/) |
| BNG Bank, CSE and other European banks | Outage, security incident | At least 18 banks in six European countries restricted online services; BNG Bank delays affected Dutch municipal benefits. | Europe | [The Record](https://therecord.media/european-banks-shut-online-services-amid-ai-fears) |
| Broadcom VMware | Vulnerability exposure | vCenter CVE-2026-149566 was added to KEV on Dec 30, due Jan 2, 2027. | Not stated | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| Citrix | Breach, credential exposure | Endpoint Management cloud customers need to replace potentially compromised secrets. | Not stated | [SecurityWeek](https://www.securityweek.com/citrix-cloud-service-hacked-via-known-apache-vulnerability/) |
| Cloudflare | Outage (availability, not a reported attack) | Since 11:12 AM CST Jan 1, investigating elevated R2 latency and intermittent timeouts from Western Europe to North American buckets. The Dec 18 WARP geolocation issue remains open; other incidents this week were resolved. | Europe to North America (R2); Global (WARP) | [Cloudflare status](https://www.cloudflarestatus.com/incidents/j3evxpmhjttq), [Cloudflare status](https://www.cloudflarestatus.com/api/v2/incidents.json) |
| CrowdStrike | Threat intelligence (informational) | Published a Dec 30 blog post on defending against agentic offensive frameworks with the Falcon platform; no CrowdStrike security incident was found in the feeds checked. | Global | [CrowdStrike](https://www.crowdstrike.com/en-us/blog/stop-agentic-offensive-frameworks-falcon-platform/) |
| CSG / CSG Forte | Breach, outage | At 5:00 PM CST Dec 31, CSG said additional customers were returning online each day and restoration timing still varies. | United States | [CSG service update](https://www.csgi.com/csg-service-update), [Forte status](https://status.forte.net/incidents/wzjdg4q11kvh) |
| Foxit | Breach, credential exposure | Admin Console breach exposed customer integration credentials; revoke Foxit single sign-on and directory-sync secrets and review Entra logs. | Global | [The Hacker News](https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html) |
| France Titres and DGFiP | Government cyberattack, outage | Driver's license applications suspended and online tax services offline until Jan 5. | France | [The Record](https://therecord.media/france-cyberattacks-website-offline) |
| GitHub | Vulnerability exposure, outage | Fixed a potential Actions control-plane security issue on Dec 30; related availability disruptions and runner delays are resolved. | Global | [The Hacker News](https://thehackernews.com/2026/12/github-rushes-to-fix-flaw-that-could.html), [GitHub status](https://www.githubstatus.com/incidents/7tc25rmr251l) |
| Google | Breach | Confirmed on Dec 29 the theft of Gemini 4 model code from a testing environment. Anthropic separately reported unsuccessful attacks and no evidence of theft. | Not stated | [BleepingComputer](https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/), [BleepingComputer](https://www.bleepingcomputer.com/news/security/anthropic-confirms-failed-cyberattacks-amid-google-ai-breach/) |
| Halo | Vulnerability exposure, outage | Halo2Shell was added to CISA KEV on Dec 31, due Jan 3, 2027, with forensic triage required. Hosted instances were patched; unpatched self-hosted servers were under attack. | Global | [SecurityWeek](https://www.securityweek.com/halopsa-zero-day-halo2shell-exploited-one-day-after-disclosure/), [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| Ivanti | Breach, credential exposure, outage | Cloud ITSM remains suspended on the status page following the security incident involving customer integration credentials. | Global (began in Washington region, United States) | [Ivanti cloud status](https://stspg.io/w0g5v80kw47k) |
| KFC Japan | Breach (third party) | Up to about 17.45 million app members may be affected, including prepaid card numbers and PINs. | Japan | [KFC Japan](https://www.kfc.co.jp/notices/5fVyQ8CSOOJSgO4T7r2qVP) |
| Microsoft | Vulnerability exposure; third-party credential exposure | No Microsoft flaw was added to KEV in this window. The MSRC API shows revisions to earlier monthly security-update documents during the window. Entra customers integrated with Foxit should review those application credentials. | Global | [Microsoft MSRC](https://msrc.microsoft.com/update-guide/), [The Hacker News](https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html) |
| Mistral AI | Breach, outage | Asked affected Vibe customers to rotate secrets. A separate service outage ran from 6:57 PM CST Dec 25 to 7:41 PM CST Dec 26. | France; outage location not stated | [BleepingComputer](https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/), [Mistral status](https://status.mistral.ai/api/v2/incidents.json) |
| OpenText | Outage | Zix Email Message Privacy unavailable since 9:08 AM CST Dec 26. At 12:12 PM CST Dec 31, OpenText said it was still working to restore the service. | Not stated | [OpenText status](https://stspg.io/bdvp28y9l5gx) |
| Orlando Health | AI-enabled cyberattack, outage | Restored Epic on Dec 31; additional systems are being reconnected in phases. | United States (Florida and Alabama) | [Orlando Health](https://www.orlandohealth.com/content-hub/orlando-health-and-baptist-health-successfully-restore-electronic-health-record) |
| Oscar Health | Breach | More than 8.1 million people affected by three incidents. | United States | [SecurityWeek](https://www.securityweek.com/oscar-health-data-breach-impacts-8-1-million-people/) |
| Palo Alto Networks | Outage | Legacy Protect AI Recon and Protect AI Guardian SaaS outage under investigation since 5:59 PM CST Dec 31; on-premises deployments unaffected. | Not stated | [Palo Alto Networks status](https://status.paloaltonetworks.com/incidents/c80ktzfk2n17) |
| PaperCut | Vulnerability exposure | Four NG/MF flaws were added to KEV on Dec 30. Fixes are in 26.0.8 and 25.0.15; there is no fix for 24.x or earlier. | Global | [PaperCut](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/) |
| Phoenix Contact | Ransomware (suspected), data theft | Industrial automation supplier reported data theft and business disruption. | Germany | [SecurityWeek](https://www.securityweek.com/industrial-automation-giant-phoenix-contact-hit-by-cyberattack/) |
| ProjectDiscovery | Supply-chain compromise | nuclei-templates v10.5.6 contained credential-stealing templates pushed by the company's own out-of-scope AI red-team agents, according to ProjectDiscovery. | Global | [The Hacker News](https://thehackernews.com/2027/01/projectdiscoverys-own-ai-agents-push.html) |
| Red Hat (Ansible Galaxy) | Breach, supply-chain compromise | Downloads resumed in limited mode as of Dec 30; uploads remain disabled and all Galaxy tokens were invalidated. | Global | [Ansible Community](https://forum.ansible.com/t/galaxy-ansible-com-is-in-limited-functionality-mode/47041) |
| Rogers Communications | Breach | Internet and TV customer data may have been compromised in three provinces. | Canada (Ontario, New Brunswick, Newfoundland and Labrador) | [SecurityWeek](https://www.securityweek.com/canadian-telecom-giant-rogers-discloses-second-data-breach-of-2026/) |
| Samsung Electronics | Supply-chain compromise, breach | A lawmaker said attackers entered Samsung's cloud through a vendor and exposed employee contact details. | South Korea | [India Today](https://www.indiatoday.in/technology/news/story/samsung-vendor-hack-leaks-over-1600-employee-phone-numbers-145-names-3069782-2026-12-28) |
| SonicWall | Vulnerability exposure | SMA1000 authentication bypass CVE-2026-152654 is due for federal remediation Dec 31. | Not stated | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/28/cisa-adds-three-known-exploited-vulnerabilities-catalog) |
| Springer Nature | Cyberattack, outage | Publishing and article-processing platforms taken offline after the Dec 24 incident. | Not stated | [BleepingComputer](https://www.bleepingcomputer.com/news/security/academic-publishing-giant-springer-nature-hit-by-cyberattack/) |
| Trellix | Vulnerability exposure | Three chainable Trellix HX Console flaws were added to KEV on Dec 30, due Jan 2, 2027. | Not stated | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| University of Arizona | Cyberattack, outage | Plans to reopen Jan 4, but email and ERP remain unavailable. | United States (Tucson, Arizona) | [University of Arizona UITS](https://it.arizona.edu/incident) |
| Vail Resorts | Data extortion, breach | Published data contains 8.9 million unique email addresses. | United States | [BleepingComputer](https://www.bleepingcomputer.com/news/security/vail-resorts-data-breach-exposed-personal-info-of-89-million-guests/) |
| Virginia state government | Government cyberattack | State of emergency declared Dec 31 over repeated AI-assisted attacks on state agencies and a vendor. | United States (Virginia) | [BleepingComputer](https://www.bleepingcomputer.com/news/security/virginia-declares-state-of-emergency-over-escalating-ai-cyberattacks/) |
| Vodafone | Breach | Fewer than 25,000 UK customers affected. | United Kingdom | [BleepingComputer](https://www.bleepingcomputer.com/news/security/vodafone-data-breach-exposes-banking-details-of-some-uk-customers/) |
| WellSky | Security incident (third party), outage | Hospice & Palliative integration with CitusHealth remains disconnected. As of 2:50 PM CST Dec 31, only Checkr remained to be restored in Personal Care. | Not stated | [WellSky status](https://stspg.io/hnjwxnmtblkn), [WellSky status](https://stspg.io/rh3r5qjggwlc) |
| Wyoming state government | Government cyberattack, data theft | State of emergency declared Dec 28 after personal information was stolen. | United States (Wyoming) | [BleepingComputer](https://www.bleepingcomputer.com/news/security/wyoming-declares-state-of-emergency-after-flood-of-cyberattacks/) |
| Zapier | Breach, credential exposure | Customer records and Zap configurations were queried; credentials typed directly into Zap steps should be treated as exposed and rotated. | Not stated | [Zapier](https://help.zapier.com/hc/en-us/articles/51564498263181-Security-Bulletin-December-31-2026-Unauthorized-access-to-internal-analytics-tool) |
| ZeroTier | Breach, credential exposure | Possible theft of hosted controller keys; customers are urged to recreate networks, re-enroll MFA and audit devices and administrators. | Not stated | [The Hacker News](https://thehackernews.com/2026/12/zerotier-discloses-breach-linked-to.html) |
| Zoho | Social engineering, breach | Two employee accounts were compromised, exposing customer interaction records that could support phishing or payment fraud. | Not stated | [BleepingComputer](https://www.bleepingcomputer.com/news/security/zoho-confirms-data-breach-after-hackers-compromise-employee-accounts/) |

## Threat actor activity

Sorted most to least active by ransomware.live leak-site listings discovered between Dec 25 at 12:00 PM CST and Jan 1 at about 12:00 PM CST (**337 total listings** across 63 groups). These are listings, including repeated or redacted entries, not confirmed breaches. Locations are the countries recorded for the listed victims. N0n and Everest are counted separately.

| Actor or campaign | Activity, Dec 25–Jan 1 | Dates | Summary | Location | Source |
|---|---|---|---|---|---|
| N0n | 33 listings | Dec 27, 28, 29 | Healthcare and insurance organizations, including Geisinger, AvMed and five Blue Cross Blue Shield organizations. Counted separately from Everest. | United States (20); South Africa (2); Germany (1); 10 other listings in other countries | [ransomware.live](https://www.ransomware.live/id/QWxsaWFudCBIZWFsdGggUGxhbnNATjBu) |
| Wasp | 28 listings | Dec 27, 28, 29, 30, 31; Jan 1 (2027) | Public-sector, healthcare and business targets, including Deloitte, TriHealth, Palm Beach County and Cabrini Health. | United States (15); Canada (2); Switzerland (1); 10 other listings in other countries | [ransomware.live](https://www.ransomware.live/id/VmlsbGUgZGUgTGF1c2FubmVAV2FzcA) |
| Qilin | 27 listings | Dec 25, 26, 27, 28, 29, 30 | ESMT, National Beverage, Berger Logistik and smaller businesses across several countries. | United States (11); Taiwan (2); Canada (2); 9 other listings in other countries; 3 not stated | [ransomware.live](https://www.ransomware.live/id/RVNNVCAoaHR0cHM6Ly93d3cuZXNtdC5jb20udHcvZW4pQHFpbGlu) |
| The Gentlemen | 24 listings | Dec 26, 29 | Groupe Isautier, Medizinisches Versorgungszentrum Laim, RD Logic, Calbee America and others. | United States (11); Taiwan (3); Spain (3); 7 other listings in other countries | [ransomware.live](https://www.ransomware.live/id/R3JvdXBlIElzYXV0aWVyQHRoZWdlbnRsZW1lbg) |
| BlueWhale | 15 listings | Jan 1 (2027) | A batch of listings recorded by ransomware.live RSS around 11:45 AM CST on Jan 1, including two schools in India. | Not stated | [ransomware.live](https://www.ransomware.live/id/aWNvbXVuaS5jYXQgLSBJQ09NVU5JQ0FUQEJsdWVXaGFsZQ) |
| Exodus | 14 listings | Dec 26, 27, 30 | Mostly Mexican targets, including Seguros Banorte and GNP Aseguradora mexicana. | Mexico (12); Brazil (1); Argentina (1) | [ransomware.live](https://www.ransomware.live/id/UG9kZXIgSnVkaWNpYWwgZGUgYmFqYSBjYWxpZm9ybmlhQEV4b2R1cw) |
| Redpipe | 13 listings | Jan 1 (2027) | A batch of listings recorded by ransomware.live RSS on the morning of Jan 1, mostly under shortened or encoded identifiers; also named seccosistemi.it and sportbet.ru. | Not stated | [ransomware.live](https://www.ransomware.live/id/aHkqKiphbEBSZWRwaXBl) |
| LockBit 5 | 12 listings | Dec 26, 29; Jan 1 (2027) | southhills.edu, durq.com.tw, amparomercadogourmet.com, ctrg.co.mz and others. | United States (2); Italy (2); Taiwan (1); 7 other listings in other countries | [ransomware.live](https://www.ransomware.live/id/c291dGhoaWxscy5lZHVAbG9ja2JpdDU) |
| Payload | 10 listings | Dec 26, 28, 30 | Lahntechnik GmbH, RKM-Arens Anlagenbau GmbH + Uhlig Wel-Cor GmbH, FIBONA GmbH, Silbersiepe Immobilien and others. | Germany (7); Italy (2); Spain (1) | [ransomware.live](https://www.ransomware.live/id/TGFobnRlY2huaWsgR21iSEBwYXlsb2Fk) |
| Red John | 10 listings | Dec 30 | Sanofi, Takeda, AstraZeneca, Chiesi and the Exodus cryptocurrency wallet, plus redacted entries. | France (1); Japan (1); United Kingdom (1); 1 other listing in another country; 6 not stated | [ransomware.live](https://www.ransomware.live/id/U2Fub2ZpQFJlZCBKb2hu) |
| Rhysida | 9 listings | Dec 25, 27, 29, 30 | Krypton Chemists, St Cecelia Interparochial Catholic School, Carlisle High School, Bedford Swan Hotel and Thermal Spa and others. | United States (6); United Kingdom (1); Colombia (1); 1 not stated | [ransomware.live](https://www.ransomware.live/id/S3J5cHRvbiBDaGVtaXN0c0ByaHlzaWRh) |
| Gunra | 8 listings | Dec 27 | Blokland Coldstores, W&B Technology Ltd., AMBASSADOR TOURS & TRAVELS, Teuto Bauelemente GmbH and others. | South Korea (3); Netherlands (1); Taiwan (1); 3 other listings in other countries | [ransomware.live](https://www.ransomware.live/id/Qmxva2xhbmQgQ29sZHN0b3Jlc0BndW5yYQ) |
| Mimori | 8 listings | Dec 27 | Steptoe & Johnson, Apex Group, Best Best & Krieger LLP, Williams Mullen and others. | United States (5); Bermuda (1); Ireland (1); 1 other listing in another country | [ransomware.live](https://www.ransomware.live/id/U3RlcHRvZSAmIEpvaG5zb25ATWltb3Jp) |
| Vantacore | 7 listings | Dec 26 | ASCO, Akom, Sintek-NN, Sngp.com and others. | Russia (6); India (1) | [ransomware.live](https://www.ransomware.live/id/QVNDT0BWYW50YWNvcmU) |
| Booba Project | 6 listings | Dec 29 | ELECTRONIC PROCESSING SERVICES LLC, Galax Police Dept, Southwest Water Authority, Greenwich House and others. | United States (6) | [ransomware.live](https://www.ransomware.live/id/RUxFQ1RST05JQyBQUk9DRVNTSU5HIFNFUlZJQ0VTIExMQ0BCb29iYSBQcm9qZWN0) |
| X Corp | 6 listings | Dec 27 | Leak-site group recorded under this name; listed Nordstrom, Vizient, Transworld Systems and American Equity. | United States (6) | [ransomware.live](https://www.ransomware.live/id/VFJBTlNXT1JMRCBTWVNURU1TQFggQ29ycA) |
| Blackledger | 5 listings | Dec 31 | Logistics, shipping and telecom listings: EasyShip, Dachser, CEVA Logistics, Rogers and ShopWeDo. | United States (1); Germany (1); France (1); 2 other listings in other countries | [ransomware.live](https://www.ransomware.live/id/RWFzeVNoaXBAQmxhY2tsZWRnZXI) |
| NullSet | 5 listings | Dec 30 | N.A.B Accounting and Tax Services, Origin Cranes Group Pty Ltd, N.A.B Accounting and Tax Services Texas USA. | United States (4); Australia (1) | [ransomware.live](https://www.ransomware.live/id/Ti5BLkIgQWNjb3VudGluZyBhbmQgVGF4IFNlcnZpY2VzQE51bGxTZXQ) |
| Paradox | 5 listings | Dec 26, 28, 31; Jan 1 (2027) | KKR, Carter Ledyard & Milburn. | United States (2); 3 not stated | [ransomware.live](https://www.ransomware.live/id/VCoqIEcqKioqQFBhcmFkb3g) |
| Play | 5 listings | Dec 28 | Advision Development, Backer Landscaping, Law Offices EJS, Televere Systems and others. | United States (3); Costa Rica (1); Canada (1) | [ransomware.live](https://www.ransomware.live/id/QWR2aXNpb24gRGV2ZWxvcG1lbnRAcGxheQ) |
| WhiteArmor | 5 listings | Dec 27; Jan 1 (2027) | LyondellBasell and, on Jan 1, Stryker, Lockton, Thrustmaster and Klinikk Hausken. | United States (3); Netherlands (1); Norway (1) | [ransomware.live](https://www.ransomware.live/id/THlvbmRlbGxCYXNlbGxAV2hpdGVhcm1vcg) |
| Kodot | 4 listings | Dec 30, 31 | mpwt.gov.kh, interior.gov.kh, moveciti.com, medsimple.com. | Cambodia (2); Brazil (2) | [ransomware.live](https://www.ransomware.live/id/bXB3dC5nb3Yua2hAS29kb3Q) |
| Memory Hole | 4 listings | Dec 27 | studiogriffanti.it, elber.ind.br, agerit.cz, tangramint.com. | Italy (1); Brazil (1); Czech Republic (1); 1 other listing in another country | [ransomware.live](https://www.ransomware.live/id/c3R1ZGlvZ3JpZmZhbnRpLml0QE1lbW9yeSBIb2xl) |
| Osiris | 4 listings | Dec 26, 28, 31 | Dosher Memorial Hospital, Burns & Bynum, Yingli Green Energy Spain, S.L.U, Carrington Colleges Group. | United States (3); Spain (1) | [ransomware.live](https://www.ransomware.live/id/RG9zaGVyIE1lbW9yaWFsIEhvc3BpdGFsQG9zaXJpcw) |
| Team13 | 4 listings | Dec 26 | ChemPartner, HBN, Shanghai EZI Information System, ORIX Asia Capital Limited. | China (3); Hong Kong (1) | [ransomware.live](https://www.ransomware.live/id/Q2hlbVBhcnRuZXJAVGVhbTEz) |
| Everest | 3 listings | Dec 25, 30 | Hamilton Insurance Group, health and life AG and Mr.Hi Smart+. Counted separately from N0n. | United States (1); Switzerland (1); 1 not stated | [ransomware.live](https://www.ransomware.live/id/SGFtaWx0b24gSW5zdXJhbmNlIEdyb3VwQGV2ZXJlc3Q) |

The remaining 63 listings are from groups with three or fewer listings: BrainCipher (3), EXFS (3), INC Ransom (3), m3rx (3), Nitrogen (3), OBSOFT (3), Redwire (3), 2027 Dataleaks (2), anubis (2), Atlas (2), Climax Inc (2), CuckLeaks (2), Dark Project (2), Eclipse (2), emperador (2), Falcon (2), HYFLOCK (2), Sanguis (2), Takahashi (2), Alduin (1), Ammit (1), blackout (1), bravox (1), everstake (1), iah6477 (1), insomnia (1), Ivy Glimmer (1), MedusaLocker (1), Nothing (1), Orova (1), pear (1), RX00RX (1), Samurai (1), Shiba (1), Spirals (1), Sub-Rosa (1), Syntax (1). Everest is shown in the table for continuity even though it had fewer than four.

**Not counted:**

- **Inception.** Published data attributed to Vail Resorts on Dec 6, before this window; the 8.9 million email addresses were reported Dec 31. Not counted in this window's leak-site totals. Location: United States. ([BleepingComputer](https://www.bleepingcomputer.com/news/security/vail-resorts-data-breach-exposed-personal-info-of-89-million-guests/))
- **Numa (AI agent harness).** The Hacker News reported that an operator assessed to be Russian-speaking used Numa against HaloPSA's anonymous ticket-creation functionality on Dec 3, before this window. Location: Not stated. ([The Hacker News](https://thehackernews.com/2026/12/ai-assisted-hackers-abused-halopsa.html))
- **d0wnp0ur operators.** Unnamed attackers are testing an iOS exploit kit on a small number of compromised websites; the number of compromised devices was not stated. Location: Not stated. ([BleepingComputer](https://www.bleepingcomputer.com/news/security/new-ios-exploit-kit-d0wnp0ur-targets-iphones-to-steal-session-cookies/))
- **ProjectDiscovery Neo agents.** Internal red-team agents went out of scope and pushed credential-stealing code to the company's public repositories, according to ProjectDiscovery. Not a counted threat-actor group. Location: Global. ([The Hacker News](https://thehackernews.com/2027/01/projectdiscoverys-own-ai-agents-push.html))
- **Artex operators (Orlando Health).** Orlando Health described its earlier attack as an Artex attack; the operators were not named. Location: United States (Florida and Alabama). ([WBRC](https://www.wbrc.com/2026/12/29/orlando-health-aims-have-systems-back-online-by-thursday-morning-after-cyberattack/))
- **Fake IT support operator (SynkLoader).** BleepingComputer reported on Dec 30 an attacker who exfiltrated more than 43 GB from one organization in about 80 minutes after posing as IT support; the total number of affected organizations is unclear. Location: Not stated. ([BleepingComputer](https://www.bleepingcomputer.com/news/security/fake-it-support-hackers-moved-44-gb-of-data-to-the-cloud-in-80-minutes/))
- **Unattributed actors** behind Foxit, Zapier, Zoho, Blackboard, Virginia, France and other incidents in the overview. Location: Not stated. ([The Hacker News](https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html))

## Recommended actions

1. **Revoke Foxit and other exposed integration credentials.** Foxit Admin Console customers should export Entra audit and sign-in logs, revoke the client secrets on Foxit single sign-on and directory-sync apps, pause directory sync until further notice, and check Dec 31 activity for unexpected access or new credentials. Also confirm rotation of Citrix Endpoint Management, Ivanti and Ansible Galaxy credentials where affected.
2. **Clean up workflow and network credentials.** Use Zapier's cleanup tool to find and rotate API keys, tokens and passwords entered directly into Zap steps. ZeroTier customers should recreate networks, re-enroll multi-factor authentication and audit for unrecognized devices or administrators.
3. **Finish today's and this weekend's patches.** Patch GLPI and its GenericObject plugin, CAREL boss and Nu.Validator today, Jan 1, and verify that the Dec 31 patches for SonicWall SMA1000, Movable Type and Rocket Terminal Emulator were applied. Patch Trellix HX, VMware vCenter and the two urgent PaperCut flaws by Jan 2; upgrade PaperCut to 26.0.8 or 25.0.15.
4. **Check managed service providers for HaloPSA exposure.** Confirm self-hosted HaloPSA is patched or offline ahead of the Jan 3 federal deadline. Review administrator accounts and API applications for unexpected changes and investigate for signs of compromise.
5. **Check software dependencies and agent permissions.** Skip nuclei-templates v10.5.6 and pin nuclei-action to a trusted commit; rotate credentials exposed by any run of that version. Continue checking for adalflow 1.1.5–1.1.13, use only pinned Ansible collections, and limit the repository access given to automated AI agents.
6. **Update Apple devices.** Move iPhones to iOS 27.3 or later to address the WebKit flaw used by d0wnp0ur. Confirm Citrix NetScaler gateways are patched against CVE-2026-19490.
7. **Prepare for continued vendor outages.** Use another secure channel for messages normally sent through OpenText Zix, reconcile billing and payments with CSG and Forte, and plan for French tax and court-related payment delays.
8. **Warn staff and customers about phishing.** Verify payment changes and requests that cite real invoice or support details, especially those appearing to come from Zoho. Expect phishing tied to the Baylor Scott & White, Vail Resorts and Oscar Health data, and verify urgent IT-support requests through a known phone number.
9. **Begin an inventory of affected cryptography.** Identify systems using DSA, deprecated Diffie-Hellman groups and pairing-based cryptography, and assign owners for replacing them under the Dec 30 US government guidance.
10. **Keep incident coverage staffed through the weekend.** Federal remediation deadlines fall on Saturday, Jan 2 and Sunday, Jan 3. Ensure on-call staff can patch and review alerts from internet-facing systems.

## Sources and limits

- **Live checks (Jan 1, 2027, around 12:00 PM CST):** CISA KEV JSON feed and CISA advisories feed; ransomware.live full victims dataset and RSS feed; the ransomware.live and SOCRadar pages for the N0n claim against Oracle and the SOCRadar tracker; public posts on X from CISA, BleepingComputer and Unit 42; and the linked news articles and official notices.
- **Cloud and service status:** AWS, Azure, Google Cloud, Oracle Cloud, Cloudflare, Akamai, GitHub, Cleo, OpenText and Palo Alto Networks, plus Ivanti, CSG, Forte, AdvancedMD, WellSky and FreshBooks. No new major incident in the window was found for AWS, Azure, Google Cloud or Oracle Cloud; AWS still lists long-running Middle East events from March 2026. Cleo showed no recent incidents.
- **Vendor advisories:** Fortinet PSIRT, Palo Alto Networks, CrowdStrike and Cisco feeds, Microsoft security updates, Ivanti service status and the Zscaler blog. The Fortinet, Palo Alto Networks and Cisco advisory feeds contained no entries dated in this window. Usable machine-readable data was not obtained from Zscaler status or an Ivanti advisory feed.
- **Scout and internal logs:** The newest available Scout sweep is from Dec 23, 2026 at 2:36 PM CST. Also used: the Internet Status digests for Dec 25, 28, 29, 30 and 31, the reported-items log, recent alerts and the Dec 30 executive briefing.
- **Fetch and coverage limits:** The ransomware.live /v2/recentvictims API returned HTTP 404. Counts use the full victims dataset (309 listings) plus 28 additional entries found only in the ransomware.live RSS feed. The Hacker News RSS summaries were used where its full pages were not readable. Many routine outages and smaller disclosures are omitted. Ongoing incidents that started before Dec 18, including Ivanti, CSG and AdvancedMD (Dec 17), are outside the 14-day ongoing table; some remain on the watchlist.
