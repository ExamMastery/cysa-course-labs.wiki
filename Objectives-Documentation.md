`<html>
<head>
	
	<title></title>
	<meta name="generator" content="LibreOffice 25.2.4.3 (Windows)"/>
	<style type="text/css">
		@page { size: 8.5in 11in; margin: 0.79in }
		th p { font-weight: bold; orphans: 0; text-align: center; widows: 0; background: transparent }
		td p { orphans: 0; widows: 0; background: transparent }
		pre { background: transparent }
		pre.western { font-family: "Liberation Mono", monospace; font-size: 10pt }
		pre.cjk { font-size: 10pt; font-family: "NSimSun", monospace }
		pre.ctl { font-family: "Liberation Mono", monospace; font-size: 10pt }
		h4 { margin-top: 0.08in; margin-bottom: 0.08in; background: transparent; page-break-after: avoid }
		h4.western { font-family: "Liberation Serif", serif; font-weight: bold; font-size: 12pt }
		h4.cjk { font-size: 12pt; font-family: "NSimSun"; font-weight: bold }
		h4.ctl { font-family: "Arial"; font-size: 12pt; font-weight: bold }
		h3 { margin-top: 0.1in; margin-bottom: 0.08in; background: transparent; page-break-after: avoid }
		h3.western { font-family: "Liberation Serif", serif; font-weight: bold; font-size: 14pt }
		h3.cjk { font-size: 14pt; font-family: "NSimSun"; font-weight: bold }
		h3.ctl { font-family: "Arial"; font-size: 14pt; font-weight: bold }
		h2 { margin-top: 0.14in; margin-bottom: 0.08in; background: transparent; page-break-after: avoid }
		h2.western { font-family: "Liberation Serif", serif; font-weight: bold; font-size: 18pt }
		h2.cjk { font-size: 18pt; font-family: "NSimSun"; font-weight: bold }
		h2.ctl { font-family: "Arial"; font-size: 18pt; font-weight: bold }
		h1 { margin-bottom: 0.08in; background: transparent; page-break-after: avoid }
		h1.western { font-family: "Liberation Serif", serif; font-weight: bold; font-size: 24pt }
		h1.cjk { font-size: 24pt; font-family: "NSimSun"; font-weight: bold }
		h1.ctl { font-family: "Arial"; font-size: 24pt; font-weight: bold }
		p { line-height: 115%; margin-bottom: 0.1in; background: transparent }
		em { font-style: italic }
		code.western { font-family: "Liberation Mono", monospace }
		code.cjk { font-family: "NSimSun", monospace }
		code.ctl { font-family: "Liberation Mono", monospace }
		strong { font-weight: bold }
		a:link { color: #000080; text-decoration: underline }
	</style>
</head>
<body lang="en-US" link="#000080" vlink="#800000" dir="ltr"><h1 class="western">
Cybersecurity Analysis Frameworks</h1>
<p>A comprehensive guide to understanding and applying key
cybersecurity analysis frameworks for threat intelligence, incident
response, and defensive planning.</p>
<h2 class="western">Table of Contents</h2>
<ul>
	<li><p style="margin-bottom: 0in"><a href="#overview">Overview</a> 
	</p></li>
	<li><p style="margin-bottom: 0in"><a href="#cyber-kill-chain">Cyber
	Kill Chain</a> 
	</p></li>
	<li><p style="margin-bottom: 0in"><a href="#diamond-model">Diamond
	Model</a> 
	</p></li>
	<li><p style="margin-bottom: 0in"><a href="#framework-comparison">Framework
	Comparison</a> 
	</p></li>
	<li><p style="margin-bottom: 0in"><a href="#practical-applications">Practical
	Applications</a> 
	</p></li>
	<li><p style="margin-bottom: 0in"><a href="#tools-and-resources">Tools
	and Resources</a> 
	</p></li>
	<li><p style="margin-bottom: 0in"><a href="#case-studies">Case
	Studies</a> 
	</p></li>
	<li><p><a href="#references">References</a> 
	</p></li>
</ul>
<hr/>

<h2 class="western">Overview</h2>
<p>Modern cybersecurity requires structured approaches to understand,
analyze, and respond to threats. This wiki covers three fundamental
frameworks that form the backbone of threat analysis:</p>
<ul>
	<li><p style="margin-bottom: 0in"><strong>Cyber Kill Chain</strong>:
	Sequential stages of an attack 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Diamond Model</strong>:
	Relational analysis of intrusion elements 
	</p></li>
	<li><p><strong>MITRE ATT&amp;CK</strong>: Tactical and technique
	documentation (referenced) 
	</p></li>
</ul>
<p>These frameworks complement each other and provide different
perspectives on the same security incidents.</p>
<hr/>

<h2 class="western">Cyber Kill Chain</h2>
<p>The Lockheed Martin Cyber Kill Chain describes the seven stages
that advanced persistent threats (APTs) typically follow.</p>
<h3 class="western">The Seven Stages</h3>
<h4 class="western">1. Reconnaissance 
</h4>
<p><strong>Goal</strong>: Intelligence gathering and target research</p>
<p><strong>Attacker Activities</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">Social media profiling 
	</p></li>
	<li><p style="margin-bottom: 0in">DNS enumeration (<code class="western">nslookup</code>,
	<code class="western">dig</code>) 
	</p></li>
	<li><p style="margin-bottom: 0in">WHOIS lookups 
	</p></li>
	<li><p style="margin-bottom: 0in">Google dorking 
	</p></li>
	<li><p style="margin-bottom: 0in">LinkedIn employee harvesting 
	</p></li>
	<li><p>Shodan searches 
	</p></li>
</ul>
<p><strong>Defensive Measures</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">Limit public information exposure 
	</p></li>
	<li><p style="margin-bottom: 0in">Employee security awareness
	training 
	</p></li>
	<li><p style="margin-bottom: 0in">Monitor for reconnaissance
	activities 
	</p></li>
	<li><p>Implement honeypots 
	</p></li>
</ul>
<p><strong>Real-World Example</strong>: APT1 spent months researching
target organizations, mapping employee hierarchies through social
media before launching attacks.</p>
<hr/>

<h4 class="western">2. Weaponization 
</h4>
<p><strong>Goal</strong>: Creating malicious payloads and delivery
mechanisms</p>
<p><strong>Attacker Activities</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">Malware creation/customization 
	</p></li>
	<li><p style="margin-bottom: 0in">Exploit kit development 
	</p></li>
	<li><p style="margin-bottom: 0in">RAT (Remote Access Trojan) binding
		</p></li>
	<li><p style="margin-bottom: 0in">Document-based exploits 
	</p></li>
	<li><p style="margin-bottom: 0in">Supply chain poisoning 
	</p></li>
	<li><p>Zero-day weaponization 
	</p></li>
</ul>
<p><strong>Defensive Measures</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">Threat intelligence feeds 
	</p></li>
	<li><p style="margin-bottom: 0in">Malware analysis capabilities 
	</p></li>
	<li><p style="margin-bottom: 0in">Code signing verification 
	</p></li>
	<li><p>Supply chain security 
	</p></li>
</ul>
<p><strong>Real-World Example</strong>: Stuxnet combined multiple
zero-day exploits with sophisticated payload delivery, targeting
industrial control systems.</p>
<hr/>

<h4 class="western">3. Delivery 
</h4>
<p><strong>Goal</strong>: Transmitting the weapon to the target
environment</p>
<p><strong>Attacker Activities</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">Spear phishing emails 
	</p></li>
	<li><p style="margin-bottom: 0in">Malicious attachments 
	</p></li>
	<li><p style="margin-bottom: 0in">Watering hole attacks 
	</p></li>
	<li><p style="margin-bottom: 0in">USB drops 
	</p></li>
	<li><p style="margin-bottom: 0in">Compromised websites 
	</p></li>
	<li><p>Supply chain infiltration 
	</p></li>
</ul>
<p><strong>Defensive Measures</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">Email security gateways 
	</p></li>
	<li><p style="margin-bottom: 0in">User awareness training 
	</p></li>
	<li><p style="margin-bottom: 0in">Web filtering 
	</p></li>
	<li><p style="margin-bottom: 0in">USB port controls 
	</p></li>
	<li><p>Network segmentation 
	</p></li>
</ul>
<p><strong>Real-World Example</strong>: The Target breach began with
a spear-phishing email sent to an HVAC contractor.</p>
<hr/>

<h4 class="western">4. Exploitation 
</h4>
<p><strong>Goal</strong>: Triggering vulnerabilities to gain initial
access</p>
<p><strong>Attacker Activities</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">Buffer overflow exploits 
	</p></li>
	<li><p style="margin-bottom: 0in">SQL injection 
	</p></li>
	<li><p style="margin-bottom: 0in">Cross-site scripting (XSS) 
	</p></li>
	<li><p style="margin-bottom: 0in">Social engineering 
	</p></li>
	<li><p style="margin-bottom: 0in">Password attacks 
	</p></li>
	<li><p>Privilege escalation 
	</p></li>
</ul>
<p><strong>Defensive Measures</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">Patch management 
	</p></li>
	<li><p style="margin-bottom: 0in">Application security testing 
	</p></li>
	<li><p style="margin-bottom: 0in">Endpoint protection 
	</p></li>
	<li><p style="margin-bottom: 0in">Behavioral analysis 
	</p></li>
	<li><p>Zero-trust architecture 
	</p></li>
</ul>
<p><strong>Real-World Example</strong>: Equifax was breached through
an unpatched Apache Struts vulnerability (CVE-2017-5638).</p>
<hr/>

<h4 class="western">5. Installation 
</h4>
<p><strong>Goal</strong>: Installing persistent access mechanisms</p>
<p><strong>Attacker Activities</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">Backdoor installation 
	</p></li>
	<li><p style="margin-bottom: 0in">Registry modifications 
	</p></li>
	<li><p style="margin-bottom: 0in">Scheduled tasks creation 
	</p></li>
	<li><p style="margin-bottom: 0in">Service installation 
	</p></li>
	<li><p style="margin-bottom: 0in">Boot sector infection 
	</p></li>
	<li><p>Living-off-the-land techniques 
	</p></li>
</ul>
<p><strong>Defensive Measures</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">System integrity monitoring 
	</p></li>
	<li><p style="margin-bottom: 0in">Application whitelisting 
	</p></li>
	<li><p style="margin-bottom: 0in">Registry monitoring 
	</p></li>
	<li><p style="margin-bottom: 0in">Behavioral analytics 
	</p></li>
	<li><p>Regular system audits 
	</p></li>
</ul>
<p><strong>Real-World Example</strong>: APT29 (Cozy Bear) used
legitimate administrative tools like PowerShell and WMI to maintain
persistence.</p>
<hr/>

<h4 class="western">6. Command &amp; Control 
</h4>
<p><strong>Goal</strong>: Establishing communication channels for
remote control</p>
<p><strong>Attacker Activities</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">HTTP/HTTPS beaconing 
	</p></li>
	<li><p style="margin-bottom: 0in">DNS tunneling 
	</p></li>
	<li><p style="margin-bottom: 0in">Social media C2 
	</p></li>
	<li><p style="margin-bottom: 0in">Cloud service abuse 
	</p></li>
	<li><p style="margin-bottom: 0in">Peer-to-peer networks 
	</p></li>
	<li><p>Domain generation algorithms 
	</p></li>
</ul>
<p><strong>Defensive Measures</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">Network traffic analysis 
	</p></li>
	<li><p style="margin-bottom: 0in">DNS monitoring 
	</p></li>
	<li><p style="margin-bottom: 0in">Proxy/firewall rules 
	</p></li>
	<li><p style="margin-bottom: 0in">Threat hunting 
	</p></li>
	<li><p>Behavioral network analysis 
	</p></li>
</ul>
<p><strong>Real-World Example</strong>: Cobalt Strike's Beacon
payload uses malleable C2 profiles to mimic legitimate traffic
patterns.</p>
<hr/>

<h4 class="western">7. Actions on Objectives 
</h4>
<p><strong>Goal</strong>: Achieving the ultimate goal of the attack</p>
<p><strong>Attacker Activities</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">Data exfiltration 
	</p></li>
	<li><p style="margin-bottom: 0in">Lateral movement 
	</p></li>
	<li><p style="margin-bottom: 0in">Privilege escalation 
	</p></li>
	<li><p style="margin-bottom: 0in">System destruction 
	</p></li>
	<li><p style="margin-bottom: 0in">Ransomware deployment 
	</p></li>
	<li><p>Intellectual property theft 
	</p></li>
</ul>
<p><strong>Defensive Measures</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">Data loss prevention (DLP) 
	</p></li>
	<li><p style="margin-bottom: 0in">User behavior analytics 
	</p></li>
	<li><p style="margin-bottom: 0in">Network segmentation 
	</p></li>
	<li><p style="margin-bottom: 0in">Privileged access management 
	</p></li>
	<li><p>Incident response planning 
	</p></li>
</ul>
<p><strong>Real-World Example</strong>: Sony Pictures attackers spent
weeks moving laterally before deploying destructive malware and
leaking data.</p>
<hr/>

<h3 class="western">Key Kill Chain Insights</h3>
<p style="margin-right: 0.39in; margin-left: 0.39in"><strong> Early
Detection is Critical</strong>: The earlier you detect and disrupt
the kill chain, the less damage attackers can cause.</p>
<p style="margin-right: 0.39in; margin-left: 0.39in"><strong> Defense
in Depth</strong>: No single control can stop determined attackers -
layer defenses across all stages.</p>
<p style="margin-right: 0.39in; margin-left: 0.39in"><strong> Threat
Hunting</strong>: Proactively look for indicators of each stage
rather than waiting for alerts.</p>
<p style="margin-right: 0.39in; margin-left: 0.39in"><strong>
Disruption over Attribution</strong>: Focus on breaking the chain
rather than identifying the attacker.</p>
<hr/>

<h2 class="western">Diamond Model</h2>
<p>The Diamond Model analyzes cyber intrusions through four core
features and their relationships, providing a structured approach to
understanding attack elements and their connections.</p>
<h3 class="western">Core Features</h3>
<pre class="western" style="line-height: 150%; text-align: left; border: none; padding: 0in; background: transparent"><code class="western"><font color="#abb2bf"><span style="background: transparent">        </span></font></code><code class="western"><font color="#abb2bf"><font face="var font-mono"><span style="background: transparent">Adversary</span></font></font></code>
<code class="western"><font color="#abb2bf"><span style="background: transparent">           △</span></font></code>
<code class="western"><font color="#abb2bf"><span style="background: transparent">          </span></font></code><code class="western"><font color="#abb2bf"><font face="var font-mono"><span style="background: transparent">/|\</span></font></font></code>
<code class="western"><font color="#abb2bf"><span style="background: transparent">         </span></font></code><code class="western"><font color="#abb2bf"><font face="var font-mono"><span style="background: transparent">/ | \</span></font></font></code>
<code class="western"><font color="#abb2bf"><span style="background: transparent">        </span></font></code><code class="western"><font color="#abb2bf"><font face="var font-mono"><span style="background: transparent">/  |  \</span></font></font></code>
<code class="western"><font color="#abb2bf"><font face="var font-mono"><span style="background: transparent">Infrastructure ——— Capability</span></font></font></code>
<code class="western"><font color="#abb2bf"><span style="background: transparent">        </span></font></code><code class="western"><font color="#abb2bf"><font face="var font-mono"><span style="background: transparent">\  |  /</span></font></font></code>
<code class="western"><font color="#abb2bf"><span style="background: transparent">         </span></font></code><code class="western"><font color="#abb2bf"><font face="var font-mono"><span style="background: transparent">\ | /</span></font></font></code>
<code class="western"><font color="#abb2bf"><span style="background: transparent">          </span></font></code><code class="western"><font color="#abb2bf"><font face="var font-mono"><span style="background: transparent">\|/</span></font></font></code>
<code class="western"><font color="#abb2bf"><span style="background: transparent">           ▽</span></font></code>
<code class="western"><font color="#abb2bf"><span style="background: transparent">         </span></font></code><code class="western"><font color="#abb2bf"><font face="var font-mono"><span style="background: transparent">Victim</span></font></font></code></pre><h4 class="western">
 Adversary</h4>
<p><strong>Definition</strong>: The actor or organization conducting
the intrusion activity</p>
<p><strong>Key Questions</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">Who is conducting this attack? 
	</p></li>
	<li><p style="margin-bottom: 0in">What are their motivations? 
	</p></li>
	<li><p style="margin-bottom: 0in">What resources do they have? 
	</p></li>
	<li><p style="margin-bottom: 0in">What is their skill level? 
	</p></li>
	<li><p>Are they part of a known group? 
	</p></li>
</ul>
<p><strong>Examples</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">APT groups (APT1, Lazarus, etc.) 
	</p></li>
	<li><p style="margin-bottom: 0in">Cybercriminal organizations 
	</p></li>
	<li><p style="margin-bottom: 0in">Nation-state actors 
	</p></li>
	<li><p style="margin-bottom: 0in">Insider threats 
	</p></li>
	<li><p>Hacktivist groups 
	</p></li>
</ul>
<hr/>

<h4 class="western"> Capability</h4>
<p><strong>Definition</strong>: The tools and techniques used by the
adversary</p>
<p><strong>Key Questions</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">What malware was used? 
	</p></li>
	<li><p style="margin-bottom: 0in">What vulnerabilities were
	exploited? 
	</p></li>
	<li><p style="margin-bottom: 0in">What techniques were employed? 
	</p></li>
	<li><p style="margin-bottom: 0in">How sophisticated are the tools? 
	</p></li>
	<li><p>Are these custom or off-the-shelf? 
	</p></li>
</ul>
<p><strong>Examples</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">Custom malware families 
	</p></li>
	<li><p style="margin-bottom: 0in">Living-off-the-land techniques 
	</p></li>
	<li><p style="margin-bottom: 0in">Zero-day exploits 
	</p></li>
	<li><p style="margin-bottom: 0in">Social engineering tactics 
	</p></li>
	<li><p>Command injection tools 
	</p></li>
</ul>
<hr/>

<h4 class="western"> Infrastructure</h4>
<p><strong>Definition</strong>: The physical or logical communication
structures used</p>
<p><strong>Key Questions</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">What C2 servers were used? 
	</p></li>
	<li><p style="margin-bottom: 0in">What domains were registered? 
	</p></li>
	<li><p style="margin-bottom: 0in">What hosting providers? 
	</p></li>
	<li><p style="margin-bottom: 0in">What communication protocols? 
	</p></li>
	<li><p>How was traffic routed? 
	</p></li>
</ul>
<p><strong>Examples</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">Command &amp; control servers 
	</p></li>
	<li><p style="margin-bottom: 0in">Compromised websites 
	</p></li>
	<li><p style="margin-bottom: 0in">Domain names 
	</p></li>
	<li><p style="margin-bottom: 0in">IP addresses 
	</p></li>
	<li><p>Cloud services 
	</p></li>
</ul>
<hr/>

<h4 class="western"> Victim</h4>
<p><strong>Definition</strong>: The target of the adversary's
activity</p>
<p><strong>Key Questions</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">Who or what was targeted? 
	</p></li>
	<li><p style="margin-bottom: 0in">Why were they chosen? 
	</p></li>
	<li><p style="margin-bottom: 0in">What assets were at risk? 
	</p></li>
	<li><p style="margin-bottom: 0in">What is their profile? 
	</p></li>
	<li><p>Are there patterns in targeting? 
	</p></li>
</ul>
<p><strong>Examples</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in">Specific individuals 
	</p></li>
	<li><p style="margin-bottom: 0in">Industry sectors 
	</p></li>
	<li><p style="margin-bottom: 0in">Government agencies 
	</p></li>
	<li><p style="margin-bottom: 0in">Critical infrastructure 
	</p></li>
	<li><p>Geographic regions 
	</p></li>
</ul>
<h3 class="western">Meta-Features</h3>
<p>Meta-features provide additional context to the core diamond:</p>

Feature | Description | Examples
-- | -- | --
Timestamp | When did the 				activity occur? | Attack 				duration, time zones, operational hours
Phase | What stage 				of the attack lifecycle? | Reconnaissance, 				Initial Access, Persistence
Result | What was the 				outcome or impact? | Data theft, 				system disruption, intelligence gathering
Direction | Flow of 				activity between vertices | Adversary → 				Victim, Infrastructure ← Capability
Methodology | General 				approach or attack class | Spear 				phishing, watering hole, supply chain
Resources | What was 				needed to conduct the activity? | Financial 				resources, technical skills, time


<hr/>

<h2 class="western">Tools and Resources</h2>
<h3 class="western">Analysis Tools</h3>
<ul>
	<li><p style="margin-bottom: 0in"><strong>MISP</strong>: Malware
	Information Sharing Platform 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>OpenIOC</strong>:
	Framework for sharing threat intelligence 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Yara</strong>: Pattern
	matching for malware research 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Maltego</strong>: Link
	analysis and data mining 
	</p></li>
	<li><p><strong>TheHive</strong>: Incident response platform 
	</p></li>
</ul>
<h3 class="western">Threat Intelligence Platforms</h3>
<ul>
	<li><p style="margin-bottom: 0in"><strong>MITRE ATT&amp;CK
	Navigator</strong>: Technique visualization 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Cyber Threat Alliance</strong>:
	Industry collaboration 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>STIX/TAXII</strong>:
	Structured threat information sharing 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Recorded Future</strong>:
	Commercial threat intelligence 
	</p></li>
	<li><p><strong>IBM X-Force</strong>: Threat intelligence platform 
	</p></li>
</ul>
<h3 class="western">Open Source Resources</h3>
<ul>
	<li><p style="margin-bottom: 0in"><strong>MITRE ATT&amp;CK</strong>:
	Adversary tactics and techniques 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Cyber Kill Chain</strong>:
	Lockheed Martin framework 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Diamond Model</strong>:
	Academic research papers 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>NIST Cybersecurity
	Framework</strong>: Risk management 
	</p></li>
	<li><p><strong>SANS Reading Room</strong>: Research papers and case
	studies 
	</p></li>
</ul>
<hr/>

<h2 class="western">Case Studies</h2>
<h3 class="western">Case Study 1: APT1 (Comment Crew)</h3>
<p><strong>Diamond Analysis</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in"><strong> Adversary</strong>:
	Chinese PLA Unit 61398 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong> Capability</strong>:
	Custom malware (BACKDOOR.APT1, WEBC2-*) 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong> Infrastructure</strong>:
	Command servers in China, compromised websites 
	</p></li>
	<li><p><strong> Victim</strong>: 141+ organizations across 20+
	industries 
	</p></li>
</ul>
<p><strong>Kill Chain Mapping</strong>:</p>
<ol>
	<li><p style="margin-bottom: 0in"><strong>Reconnaissance</strong>:
	Extensive OSINT on target organizations 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Weaponization</strong>:
	Custom malware development 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Delivery</strong>:
	Spear-phishing emails 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Exploitation</strong>:
	Client-side vulnerabilities 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Installation</strong>:
	Multiple backdoors for persistence 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>C2</strong>: Consistent
	infrastructure patterns 
	</p></li>
	<li><p><strong>Actions</strong>: Long-term data exfiltration 
	</p></li>
</ol>
<p><strong>Key Insights</strong>: Systematic, patient approach with
consistent infrastructure patterns enabled comprehensive attribution
analysis.</p>
<hr/>

<h3 class="western">Case Study 2: Stuxnet</h3>
<p><strong>Diamond Analysis</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in"><strong> Adversary</strong>:
	Nation-state actors (attributed to US/Israel) 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong> Capability</strong>:
	Multiple zero-days, PLC rootkit 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong> Infrastructure</strong>:
	Air-gapped delivery via USB, P2P updates 
	</p></li>
	<li><p><strong> Victim</strong>: Iranian nuclear facilities (Natanz)
		</p></li>
</ul>
<p><strong>Kill Chain Mapping</strong>:</p>
<ol>
	<li><p style="margin-bottom: 0in"><strong>Reconnaissance</strong>:
	Detailed intelligence on target facilities 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Weaponization</strong>:
	Sophisticated multi-stage payload 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Delivery</strong>:
	USB-based delivery to air-gapped systems 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Exploitation</strong>:
	Four zero-day vulnerabilities 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Installation</strong>:
	Rootkit with industrial control focus 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>C2</strong>: Peer-to-peer
	update mechanism 
	</p></li>
	<li><p><strong>Actions</strong>: Physical destruction of centrifuges
		</p></li>
</ol>
<p><strong>Key Insights</strong>: Demonstrates how infrastructure can
be minimal when targeting air-gapped systems through physical
delivery mechanisms.</p>
<hr/>

<h3 class="western">Case Study 3: Target Breach (2013)</h3>
<p><strong>Diamond Analysis</strong>:</p>
<ul>
	<li><p style="margin-bottom: 0in"><strong> Adversary</strong>:
	Cybercriminal group (potentially Eastern European) 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong> Capability</strong>: RAM
	scraping malware, credential theft 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong> Infrastructure</strong>:
	Compromised FTP server in Russia 
	</p></li>
	<li><p><strong> Victim</strong>: Target customers (40M+ credit cards
	affected) 
	</p></li>
</ul>
<p><strong>Kill Chain Mapping</strong>:</p>
<ol>
	<li><p style="margin-bottom: 0in"><strong>Reconnaissance</strong>:
	Third-party vendor research 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Weaponization</strong>:
	Customized POS malware 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Delivery</strong>:
	Spear-phishing to HVAC contractor 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Exploitation</strong>:
	Credential compromise 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Installation</strong>:
	Network propagation to POS systems 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>C2</strong>: External FTP
	server for data staging 
	</p></li>
	<li><p><strong>Actions</strong>: Credit card data exfiltration 
	</p></li>
</ol>
<p><strong>Key Insights</strong>: Shows how third-party relationships
can be exploited to reach high-value targets through supply chain
compromise.</p>
<hr/>

<h2 class="western">Best Practices</h2>
<h3 class="western">Framework Implementation</h3>
<ol>
	<li><p style="margin-bottom: 0in"><strong>Start Simple</strong>:
	Begin with basic kill chain analysis before advancing to complex
	diamond relationships 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Document Everything</strong>:
	Maintain detailed records of analysis for future correlation 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Share Intelligence</strong>:
	Collaborate with industry peers and threat sharing communities 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Continuous Learning</strong>:
	Stay updated with evolving tactics and techniques 
	</p></li>
	<li><p><strong>Tool Integration</strong>: Implement platforms that
	support structured analysis 
	</p></li>
</ol>
<h3 class="western">Common Pitfalls to Avoid</h3>
<p> <strong>Over-attribution</strong>: Don't jump to conclusions
without sufficient evidence<br/>
 <strong>Linear thinking</strong>:
Attacks don't always follow the kill chain sequentially<br/>
 <strong>Siloed
analysis</strong>: Consider all diamond vertices, not just technical
indicators<br/>
 <strong>Static models</strong>: Update your
understanding as new information emerges<br/>
 <strong>Tool
dependency</strong>: Frameworks are thinking aids, not automated
solutions</p>
<h3 class="western">Success Metrics</h3>
<ul>
	<li><p style="margin-bottom: 0in"><strong>Detection Time</strong>:
	How quickly are you identifying each kill chain stage? 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Attribution Accuracy</strong>:
	How well are you profiling adversaries over time? 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Prediction Success</strong>:
	Can you anticipate adversary next moves? 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Response Effectiveness</strong>:
	Are you disrupting attacks at optimal points? 
	</p></li>
	<li><p><strong>Intelligence Quality</strong>: How actionable is your
	threat intelligence? 
	</p></li>
</ul>
<hr/>

<h2 class="western">References</h2>
<h3 class="western">Primary Sources</h3>
<ol>
	<li><p style="margin-bottom: 0in"><a href="https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html">Lockheed
	Martin Cyber Kill Chain</a> 
	</p></li>
	<li><p style="margin-bottom: 0in"><a href="https://apps.dtic.mil/dtic/tr/fulltext/u2/a586960.pdf">Diamond
	Model of Intrusion Analysis</a> - Caltagirone, Pendergast, Betz 
	</p></li>
	<li><p style="margin-bottom: 0in"><a href="https://attack.mitre.org/">MITRE
	ATT&amp;CK Framework</a> 
	</p></li>
	<li><p><a href="https://www.nist.gov/cyberframework">NIST
	Cybersecurity Framework</a> 
	</p></li>
</ol>
<h3 class="western">Academic Papers</h3>
<ul>
	<li><p style="margin-bottom: 0in">&quot;The Diamond Model of
	Intrusion Analysis&quot; (2013) - Center for Cyber Threat Analysis 
	</p></li>
	<li><p style="margin-bottom: 0in">&quot;Intelligence-Driven Computer
	Network Defense&quot; (2010) - Hutchins, Cloppert, Amin 
	</p></li>
	<li><p>&quot;APT1: Exposing One of China's Cyber Espionage Units&quot;
	(2013) - Mandiant 
	</p></li>
</ul>
<h3 class="western">Industry Resources</h3>
<ul>
	<li><p style="margin-bottom: 0in"><a href="https://www.sans.org/reading-room/">SANS
	Reading Room</a> 
	</p></li>
	<li><p style="margin-bottom: 0in"><a href="https://www.fireeye.com/current-threats.html">FireEye
	Threat Research</a> 
	</p></li>
	<li><p style="margin-bottom: 0in"><a href="https://www.crowdstrike.com/cybersecurity-101/">CrowdStrike
	Intelligence</a> 
	</p></li>
	<li><p><a href="https://www.recordedfuture.com/research/">Recorded
	Future Research</a> 
	</p></li>
</ul>
<hr/>

<h2 class="western">Contributing</h2>
<p>This wiki is a living document. To contribute:</p>
<ol>
	<li><p style="margin-bottom: 0in"><strong>Fork the repository</strong>
		</p></li>
	<li><p style="margin-bottom: 0in"><strong>Create a feature branch</strong>
	(<code class="western">git checkout -b feature/new-framework</code>)
		</p></li>
	<li><p style="margin-bottom: 0in"><strong>Make your changes</strong>
	with proper documentation 
	</p></li>
	<li><p style="margin-bottom: 0in"><strong>Submit a pull request</strong>
	with detailed description 
	</p></li>
	<li><p><strong>Participate in review process</strong> 
	</p></li>
</ol>
<h3 class="western">Contribution Guidelines</h3>
<ul>
	<li><p style="margin-bottom: 0in">Follow existing formatting and
	structure 
	</p></li>
	<li><p style="margin-bottom: 0in">Include real-world examples where
	possible 
	</p></li>
	<li><p style="margin-bottom: 0in">Cite authoritative sources 
	</p></li>
	<li><p style="margin-bottom: 0in">Test any code examples 
	</p></li>
	<li><p>Update table of contents if needed 
	</p></li>
</ul>
<hr/>

<h2 class="western">License</h2>
<p>This documentation is available under the <a href="http://LICENSE/">MIT
License</a>. Feel free to use, modify, and distribute with proper
attribution.</p>
<hr/>

<p><em>Last updated: August 2025</em><br/>
<em>Maintainer: [Your
GitHub Username]</em><br/>
<em>Version: 1.0</em></p>
<p style="line-height: 100%; margin-bottom: 0in"><br/>

</p>
</body>
</html>Cybersecurity Analysis Frameworks
A comprehensive guide to understanding and applying key cybersecurity analysis frameworks for threat intelligence, incident response, and defensive planning.
Table of Contents
    • [Overview](https://github.com/ExamMastery/cysa-course-labs/wiki/_new#overview) 
    • [Cyber Kill Chain](https://github.com/ExamMastery/cysa-course-labs/wiki/_new#cyber-kill-chain) 
    • [Diamond Model](https://github.com/ExamMastery/cysa-course-labs/wiki/_new#diamond-model) 
    • [Framework Comparison](https://github.com/ExamMastery/cysa-course-labs/wiki/_new#framework-comparison) 
    • [Practical Applications](https://github.com/ExamMastery/cysa-course-labs/wiki/_new#practical-applications) 
    • [Tools and Resources](https://github.com/ExamMastery/cysa-course-labs/wiki/_new#tools-and-resources) 
    • [Case Studies](https://github.com/ExamMastery/cysa-course-labs/wiki/_new#case-studies) 
    • [References](https://github.com/ExamMastery/cysa-course-labs/wiki/_new#references) 

Overview
Modern cybersecurity requires structured approaches to understand, analyze, and respond to threats. This wiki covers three fundamental frameworks that form the backbone of threat analysis:
    • Cyber Kill Chain: Sequential stages of an attack 
    • Diamond Model: Relational analysis of intrusion elements 
    • MITRE ATT&CK: Tactical and technique documentation (referenced) 
These frameworks complement each other and provide different perspectives on the same security incidents.

Cyber Kill Chain
The Lockheed Martin Cyber Kill Chain describes the seven stages that advanced persistent threats (APTs) typically follow.
The Seven Stages
1. Reconnaissance 
Goal: Intelligence gathering and target research
Attacker Activities:
    • Social media profiling 
    • DNS enumeration (nslookup, dig) 
    • WHOIS lookups 
    • Google dorking 
    • LinkedIn employee harvesting 
    • Shodan searches 
Defensive Measures:
    • Limit public information exposure 
    • Employee security awareness training 
    • Monitor for reconnaissance activities 
    • Implement honeypots 
Real-World Example: APT1 spent months researching target organizations, mapping employee hierarchies through social media before launching attacks.

2. Weaponization 
Goal: Creating malicious payloads and delivery mechanisms
Attacker Activities:
    • Malware creation/customization 
    • Exploit kit development 
    • RAT (Remote Access Trojan) binding 
    • Document-based exploits 
    • Supply chain poisoning 
    • Zero-day weaponization 
Defensive Measures:
    • Threat intelligence feeds 
    • Malware analysis capabilities 
    • Code signing verification 
    • Supply chain security 
Real-World Example: Stuxnet combined multiple zero-day exploits with sophisticated payload delivery, targeting industrial control systems.

3. Delivery 
Goal: Transmitting the weapon to the target environment
Attacker Activities:
    • Spear phishing emails 
    • Malicious attachments 
    • Watering hole attacks 
    • USB drops 
    • Compromised websites 
    • Supply chain infiltration 
Defensive Measures:
    • Email security gateways 
    • User awareness training 
    • Web filtering 
    • USB port controls 
    • Network segmentation 
Real-World Example: The Target breach began with a spear-phishing email sent to an HVAC contractor.

4. Exploitation 
Goal: Triggering vulnerabilities to gain initial access
Attacker Activities:
    • Buffer overflow exploits 
    • SQL injection 
    • Cross-site scripting (XSS) 
    • Social engineering 
    • Password attacks 
    • Privilege escalation 
Defensive Measures:
    • Patch management 
    • Application security testing 
    • Endpoint protection 
    • Behavioral analysis 
    • Zero-trust architecture 
Real-World Example: Equifax was breached through an unpatched Apache Struts vulnerability (CVE-2017-5638).

5. Installation 
Goal: Installing persistent access mechanisms
Attacker Activities:
    • Backdoor installation 
    • Registry modifications 
    • Scheduled tasks creation 
    • Service installation 
    • Boot sector infection 
    • Living-off-the-land techniques 
Defensive Measures:
    • System integrity monitoring 
    • Application whitelisting 
    • Registry monitoring 
    • Behavioral analytics 
    • Regular system audits 
Real-World Example: APT29 (Cozy Bear) used legitimate administrative tools like PowerShell and WMI to maintain persistence.

6. Command & Control 
Goal: Establishing communication channels for remote control
Attacker Activities:
    • HTTP/HTTPS beaconing 
    • DNS tunneling 
    • Social media C2 
    • Cloud service abuse 
    • Peer-to-peer networks 
    • Domain generation algorithms 
Defensive Measures:
    • Network traffic analysis 
    • DNS monitoring 
    • Proxy/firewall rules 
    • Threat hunting 
    • Behavioral network analysis 
Real-World Example: Cobalt Strike's Beacon payload uses malleable C2 profiles to mimic legitimate traffic patterns.

7. Actions on Objectives 
Goal: Achieving the ultimate goal of the attack
Attacker Activities:
    • Data exfiltration 
    • Lateral movement 
    • Privilege escalation 
    • System destruction 
    • Ransomware deployment 
    • Intellectual property theft 
Defensive Measures:
    • Data loss prevention (DLP) 
    • User behavior analytics 
    • Network segmentation 
    • Privileged access management 
    • Incident response planning 
Real-World Example: Sony Pictures attackers spent weeks moving laterally before deploying destructive malware and leaking data.

Key Kill Chain Insights
 Early Detection is Critical: The earlier you detect and disrupt the kill chain, the less damage attackers can cause.
 Defense in Depth: No single control can stop determined attackers - layer defenses across all stages.
 Threat Hunting: Proactively look for indicators of each stage rather than waiting for alerts.
 Disruption over Attribution: Focus on breaking the chain rather than identifying the attacker.

Diamond Model
The Diamond Model analyzes cyber intrusions through four core features and their relationships, providing a structured approach to understanding attack elements and their connections.
Core Features
        Adversary
           △
          /|\
         / | \
        /  |  \
Infrastructure ——— Capability
        \  |  /
         \ | /
          \|/
           ▽
         Victim
 Adversary
Definition: The actor or organization conducting the intrusion activity
Key Questions:
    • Who is conducting this attack? 
    • What are their motivations? 
    • What resources do they have? 
    • What is their skill level? 
    • Are they part of a known group? 
Examples:
    • APT groups (APT1, Lazarus, etc.) 
    • Cybercriminal organizations 
    • Nation-state actors 
    • Insider threats 
    • Hacktivist groups 

 Capability
Definition: The tools and techniques used by the adversary
Key Questions:
    • What malware was used? 
    • What vulnerabilities were exploited? 
    • What techniques were employed? 
    • How sophisticated are the tools? 
    • Are these custom or off-the-shelf? 
Examples:
    • Custom malware families 
    • Living-off-the-land techniques 
    • Zero-day exploits 
    • Social engineering tactics 
    • Command injection tools 

 Infrastructure
Definition: The physical or logical communication structures used
Key Questions:
    • What C2 servers were used? 
    • What domains were registered? 
    • What hosting providers? 
    • What communication protocols? 
    • How was traffic routed? 
Examples:
    • Command & control servers 
    • Compromised websites 
    • Domain names 
    • IP addresses 
    • Cloud services 

 Victim
Definition: The target of the adversary's activity
Key Questions:
    • Who or what was targeted? 
    • Why were they chosen? 
    • What assets were at risk? 
    • What is their profile? 
    • Are there patterns in targeting? 
Examples:
    • Specific individuals 
    • Industry sectors 
    • Government agencies 
    • Critical infrastructure 
    • Geographic regions 
Meta-Features
Meta-features provide additional context to the core diamond:
Feature	Description	Examples
Timestamp	When did the activity occur?	Attack duration, time zones, operational hours
Phase	What stage of the attack lifecycle?	Reconnaissance, Initial Access, Persistence
Result	What was the outcome or impact?	Data theft, system disruption, intelligence gathering
Direction	Flow of activity between vertices	Adversary → Victim, Infrastructure ← Capability
Methodology	General approach or attack class	Spear phishing, watering hole, supply chain
Resources	What was needed to conduct the activity?	Financial resources, technical skills, time
Diamond Model Applications
 Threat Intelligence
    • Correlate activities across different incidents 
    • Identify patterns in adversary behavior 
    • Predict future targeting and techniques 
 Incident Response
    • Structure investigation findings 
    • Identify gaps in understanding 
    • Guide collection priorities 
 Attribution Analysis
    • Link related campaigns 
    • Build adversary profiles 
    • Track capability evolution 
 Defensive Planning
    • Identify defensive gaps 
    • Prioritize security investments 
    • Develop detection strategies 

Framework Comparison
Aspect	Cyber Kill Chain	Diamond Model
Purpose	Sequential attack analysis	Relational intrusion analysis
Focus	Temporal progression	Element relationships
Best For	Understanding attack flow	Understanding attack context
Strength	Clear defensive checkpoints	Comprehensive threat profiling
Limitation	Linear assumption	Complex relationship mapping
Use Case	Incident response, prevention	Threat intelligence, attribution
When to Use Each Framework
Use Kill Chain When:
    • Analyzing an ongoing incident 
    • Planning defensive controls 
    • Training security teams 
    • Developing detection rules 
Use Diamond Model When:
    • Building threat intelligence 
    • Conducting attribution analysis 
    • Correlating multiple incidents 
    • Strategic threat assessment 

Practical Applications
Incident Response Workflow
    1. Initial Triage (Kill Chain) 
        ◦ Identify which stage of the kill chain 
        ◦ Determine what defenses failed 
        ◦ Prioritize containment actions 
    2. Deep Analysis (Diamond Model) 
        ◦ Map out all four vertices 
        ◦ Identify relationships and patterns 
        ◦ Build comprehensive threat profile 
    3. Intelligence Development 
        ◦ Correlate with known campaigns 
        ◦ Update threat actor profiles 
        ◦ Share indicators with community 
Threat Hunting Process
mermaid
graph TD
    A[Hypothesis] --> B[Data Collection]
    B --> C[Kill Chain Mapping]
    C --> D[Diamond Analysis]
    D --> E[Pattern Recognition]
    E --> F[IOC Development]
    F --> G[Detection Rules]
    G --> H[Continuous Monitoring]
Detection Strategy
Kill Chain Stage	Detection Methods	Diamond Vertex
Reconnaissance	DNS monitoring, honeypots	Infrastructure
Weaponization	Threat intelligence feeds	Capability
Delivery	Email security, web filtering	Infrastructure
Exploitation	Behavioral analysis, patches	Capability
Installation	Integrity monitoring	Victim
C2	Network analysis, DNS monitoring	Infrastructure
Actions	DLP, user behavior analytics	Adversary

Tools and Resources
Analysis Tools
    • MISP: Malware Information Sharing Platform 
    • OpenIOC: Framework for sharing threat intelligence 
    • Yara: Pattern matching for malware research 
    • Maltego: Link analysis and data mining 
    • TheHive: Incident response platform 
Threat Intelligence Platforms
    • MITRE ATT&CK Navigator: Technique visualization 
    • Cyber Threat Alliance: Industry collaboration 
    • STIX/TAXII: Structured threat information sharing 
    • Recorded Future: Commercial threat intelligence 
    • IBM X-Force: Threat intelligence platform 
Open Source Resources
    • MITRE ATT&CK: Adversary tactics and techniques 
    • Cyber Kill Chain: Lockheed Martin framework 
    • Diamond Model: Academic research papers 
    • NIST Cybersecurity Framework: Risk management 
    • SANS Reading Room: Research papers and case studies 

Case Studies
Case Study 1: APT1 (Comment Crew)
Diamond Analysis:
    •  Adversary: Chinese PLA Unit 61398 
    •  Capability: Custom malware (BACKDOOR.APT1, WEBC2-*) 
    •  Infrastructure: Command servers in China, compromised websites 
    •  Victim: 141+ organizations across 20+ industries 
Kill Chain Mapping:
    1. Reconnaissance: Extensive OSINT on target organizations 
    2. Weaponization: Custom malware development 
    3. Delivery: Spear-phishing emails 
    4. Exploitation: Client-side vulnerabilities 
    5. Installation: Multiple backdoors for persistence 
    6. C2: Consistent infrastructure patterns 
    7. Actions: Long-term data exfiltration 
Key Insights: Systematic, patient approach with consistent infrastructure patterns enabled comprehensive attribution analysis.

Case Study 2: Stuxnet
Diamond Analysis:
    •  Adversary: Nation-state actors (attributed to US/Israel) 
    •  Capability: Multiple zero-days, PLC rootkit 
    •  Infrastructure: Air-gapped delivery via USB, P2P updates 
    •  Victim: Iranian nuclear facilities (Natanz) 
Kill Chain Mapping:
    1. Reconnaissance: Detailed intelligence on target facilities 
    2. Weaponization: Sophisticated multi-stage payload 
    3. Delivery: USB-based delivery to air-gapped systems 
    4. Exploitation: Four zero-day vulnerabilities 
    5. Installation: Rootkit with industrial control focus 
    6. C2: Peer-to-peer update mechanism 
    7. Actions: Physical destruction of centrifuges 
Key Insights: Demonstrates how infrastructure can be minimal when targeting air-gapped systems through physical delivery mechanisms.

Case Study 3: Target Breach (2013)
Diamond Analysis:
    •  Adversary: Cybercriminal group (potentially Eastern European) 
    •  Capability: RAM scraping malware, credential theft 
    •  Infrastructure: Compromised FTP server in Russia 
    •  Victim: Target customers (40M+ credit cards affected) 
Kill Chain Mapping:
    1. Reconnaissance: Third-party vendor research 
    2. Weaponization: Customized POS malware 
    3. Delivery: Spear-phishing to HVAC contractor 
    4. Exploitation: Credential compromise 
    5. Installation: Network propagation to POS systems 
    6. C2: External FTP server for data staging 
    7. Actions: Credit card data exfiltration 
Key Insights: Shows how third-party relationships can be exploited to reach high-value targets through supply chain compromise.

Best Practices
Framework Implementation
    1. Start Simple: Begin with basic kill chain analysis before advancing to complex diamond relationships 
    2. Document Everything: Maintain detailed records of analysis for future correlation 
    3. Share Intelligence: Collaborate with industry peers and threat sharing communities 
    4. Continuous Learning: Stay updated with evolving tactics and techniques 
    5. Tool Integration: Implement platforms that support structured analysis 
Common Pitfalls to Avoid
 Over-attribution: Don't jump to conclusions without sufficient evidence
 Linear thinking: Attacks don't always follow the kill chain sequentially
 Siloed analysis: Consider all diamond vertices, not just technical indicators
 Static models: Update your understanding as new information emerges
 Tool dependency: Frameworks are thinking aids, not automated solutions
Success Metrics
    • Detection Time: How quickly are you identifying each kill chain stage? 
    • Attribution Accuracy: How well are you profiling adversaries over time? 
    • Prediction Success: Can you anticipate adversary next moves? 
    • Response Effectiveness: Are you disrupting attacks at optimal points? 
    • Intelligence Quality: How actionable is your threat intelligence? 

References
Primary Sources
    1. [Lockheed Martin Cyber Kill Chain](https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html) 
    2. [Diamond Model of Intrusion Analysis](https://apps.dtic.mil/dtic/tr/fulltext/u2/a586960.pdf) - Caltagirone, Pendergast, Betz 
    3. [MITRE ATT&CK Framework](https://attack.mitre.org/) 
    4. [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) 
Academic Papers
    • "The Diamond Model of Intrusion Analysis" (2013) - Center for Cyber Threat Analysis 
    • "Intelligence-Driven Computer Network Defense" (2010) - Hutchins, Cloppert, Amin 
    • "APT1: Exposing One of China's Cyber Espionage Units" (2013) - Mandiant 
Industry Resources
    • [SANS Reading Room](https://www.sans.org/reading-room/) 
    • [FireEye Threat Research](https://www.fireeye.com/current-threats.html) 
    • [CrowdStrike Intelligence](https://www.crowdstrike.com/cybersecurity-101/) 
    • [Recorded Future Research](https://www.recordedfuture.com/research/) 

Contributing
This wiki is a living document. To contribute:
    1. Fork the repository 
    2. Create a feature branch (git checkout -b feature/new-framework) 
    3. Make your changes with proper documentation 
    4. Submit a pull request with detailed description 
    5. Participate in review process 
Contribution Guidelines
    • Follow existing formatting and structure 
    • Include real-world examples where possible 
    • Cite authoritative sources 
    • Test any code examples 
    • Update table of contents if needed 

License
This documentation is available under the [MIT License](http://license/). Feel free to use, modify, and distribute with proper attribution.

Last updated: August 2025
Maintainer: [Your GitHub Username]
Version: 1.0`