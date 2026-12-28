# Humans as Attack Vectors — TryHackMe

**Status:** Completed
**Platform:** TryHackMe
**Focus:** Social engineering, why employees are targeted, and the SOC role in mitigating and detecting human-focused attacks.

## Overview

A computer network can be compared to a fortress: breaching the walls technically may take days, but tricking a gatekeeper into opening the door can take one message. This room examined why humans are often described as the weakest link in security, and how a SOC analyst helps defend them.

## Why humans are targeted

Attackers target people because of the access they hold, not because of who they are. A single compromised account is usually the first step of an attack rather than the final objective:

| Compromised access | What it can unlock |
| --- | --- |
| HR manager's mailbox | Employee database theft and resale |
| A wealthy user's PC running malware | Hijacked web banking session |
| IT administrator's VPN account | Entry into the corporate network |
| Government worker's shared information | Material that simplifies follow-on attacks |

Some attackers hunt for one specific person's access; others breach as many accounts as possible and decide how to use them later.

## Social engineering

Social engineering manipulates the victim into helping the attacker, knowingly or not. It exploits human psychology rather than technical flaws. A successful attempt is designed to be:

- **Trustworthy** — the attacker appears legitimate, so the victim trusts them.
- **Emotional** — it triggers urgency, fear, or curiosity, so the victim acts before thinking.

### Attack types covered

| Attack | How it works |
| --- | --- |
| Phishing | Fake email leading to a credential-harvesting login page, or carrying a malicious attachment. The most common form of social engineering. |
| Malware downloads | Victim is lured into installing malware through fake download sites, fake CAPTCHAs, malicious QR codes, or SEO poisoning. |
| Deepfakes | AI-generated audio/video impersonating executives, colleagues, or family members to authorize fraudulent actions. |
| Impersonation | Attacker pretends to be a trusted party, such as the IT department requesting account access for a "system repair". |
| Other vectors | USB drop campaigns, physical intrusion, insider threats, and fake job offers. |

## Mitigation vs detection

Defending employees involves two complementary tasks:

- **Mitigation** prevents attacks or reduces their chance and impact.
- **Detection** catches and investigates the attacks that bypass mitigation, which is where SOC skills become essential.

| Mitigation measure | Purpose |
| --- | --- |
| Anti-phishing solution | Blocks phishing emails before users see them, reducing SOC routine load |
| Antivirus / EDR | Prevents employees from successfully running malware on corporate hosts |
| "Trust but verify" principle | Employees verify suspicious requests from "executives" or "IT", including possible deepfakes |
| Security awareness training | Teaches phishing recognition, reinforced through phishing simulations |

## The SOC role

SOC involvement varies by organization. Beyond monitoring alerts, analysts may work closely with IT and HR, propose security improvements, run company-wide training, and answer employee hotline reports of suspected attacks.

The room concluded with a practice lab acting as a SOC analyst: reviewing employees at risk and improving a security policy through a security dashboard.

## Security relevance

Technical controls can be patched and updated, but people remain susceptible to urgency, fear, and misplaced trust. Effective defense therefore layers technical mitigation with employee training, verification habits, and SOC detection for the attacks that still get through.
