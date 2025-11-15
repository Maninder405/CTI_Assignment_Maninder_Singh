# CTI_Assignment_Maninder_Singh
Task 3
Vertex	Details from Report
Adversary	A state-sponsored Russian threat actor, tracked by Microsoft as Midnight Blizzard (also referred to as APT29). (CSIAC)

Infrastructure	Corporate email accounts within Microsoft’s environment and associated systems; exfiltrated communications and authentication data used to target customer systems. (CISA)

Capability	Ability to exfiltrate email content, harvest authentication credentials (tokens, passwords) from compromise of Microsoft corporate accounts, then use those credentials to attempt further compromise of customer systems. (CSIAC)

Victim	Microsoft itself (its corporate email system), and by extension Microsoft commercial customers (government agencies, private sector) who use Microsoft corporate email services. (CISA)



Task 5
APT29, another name for Midnight Blizzard, is a Russian state-sponsored cyber-actor with experience in sophisticated espionage operations. According to CISA's Emergency Directive 24-02, this actor gained access to Microsoft Corporation's internal email systems and stole authentication tokens and private correspondence. The attacker was able to gather credentials and obtain illegal access to downstream customer systems thanks to the compromised environment, which allowed them to see email exchanges between Microsoft and its clients.
Government agencies, big businesses, and companies that use Microsoft corporate email infrastructure are their main targets in this effort. Using trust connections and significant infrastructure within Microsoft's corporate environment, the capability demonstrated includes the large-scale harvesting of credentials and ensuing credential-based attacks.
According to the Diamond Model, Midnight Blizzard is the adversary; Microsoft's corporate email systems and related authentication methods make up the infrastructure; email exfiltration, credential theft, and subsequent compromise are the capabilities; Microsoft and its clients are the victims. 
Resetting any compromised credentials or tokens, analyzing exfiltrated email content for risk, limiting and monitoring the use of privileged accounts, enabling strong multifactor authentication (MFA), and applying zero-trust principles to account access are some of the directive's main mitigation measures.



Task 6

1. How does the Diamond Model help in understanding threat actors?
The Diamond Model helps explain how an attacker operates, what tools they employ, and who they target by breaking down a cyberattack into four distinct components: adversary, infrastructure, capability, and victim. It is simpler to map out attacker behavior and determine defensive consequences when these components are separated.

2. What challenges did you face in identifying each vertex?
Differentiating between infrastructure and capability was difficult because the report frequently used the terms "systems used" (infrastructure) and "what they did" (capability) in the same sentence. Furthermore, rather than explicitly naming victims, identifying victims beyond "Microsoft + customers" requires understanding the wider consequences.

3. How could this model support proactive defense strategies?
Defenders can anticipate potential targets (e.g., corporate email systems, authentication processes) and proactively fortify those areas (e.g., enforce MFA, monitor credentials, restrict privileged access) by mapping out the adversary's infrastructure and capabilities. The victim component aids in determining which corporate divisions or services could require immediate protective attention.
<img width="468" height="645" alt="image" src="https://github.com/user-attachments/assets/a4ff1a01-3c11-4e63-8376-d83aebe1175d" />
