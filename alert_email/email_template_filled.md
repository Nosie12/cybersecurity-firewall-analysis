Security Incident Notification - NBN Team

From: Nosipho , Information Security Analyst
To: NBN Team (nbn@email)

Subject: Urgent: Malicious Activity Detected Against NBN External Network Infrastructure

Dear NBN Team,

I'm reaching out to inform you of a critical security incident that requires your immediate attention. At 03:20 UTC on March 20, 2022, our network monitoring systems identified a coordinated attack against your nbn.external.network infrastructure.
Incident Summary: Our analysis reveals that attackers attempted to exploit a vulnerability in
Spring Framework 5.3.0 by submitting malicious POST requests to the /tomcatwar.jsp endpoint. The attack payload was designed to deploy a web shell capable of executing arbitrary
system commands on the target server.

Technical Details:
• Attack Vector: Remote code execution via JSP web shell upload
• Target System: nbn.external.network (P1 Critical classification)
• Exploitation Method: Java Runtime.getRuntime().exec() command injection
• Attack Pattern: 11 distinct attempts within a 5-minute window
• Source: Multiple Australian IP addresses

Recommended Actions: Given the critical nature of this system and the sophistication of the
attack, I strongly recommend initiating your incident response procedures immediately. The
attackers demonstrated knowledge of specific vulnerabilities and targeted your infrastructure
deliberately.
I'm available to provide additional technical details, IOCs, or assist with your investigation as
needed. Please don't hesitate to contact me directly.

Best regards,
Nosipho Sithole
nosiphosthl738@gmail.com

Information Security Analyst
Telstra Security Operations Team
