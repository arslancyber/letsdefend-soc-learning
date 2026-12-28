# Introduction to SOC — My Notes

**Platform:** LetsDefend
**Status:** Lessons completed on December 12, 2026

## What a SOC is

A Security Operations Center (SOC) is the team that watches an organization's systems day and night, looks for suspicious activity, and responds before small problems become big incidents.

## Key ideas I learned

- **Why a SOC exists:** attackers do not wait for office hours, so monitoring, detection, and response need to be continuous.
- **SOC analyst role:** monitor alerts, check whether they are real or false positives, investigate, escalate when needed, and document everything.
- **SIEM:** a Security Information and Event Management system collects logs from many sources (servers, firewalls, endpoints) in one place so analysts can search, correlate, and alert on them.
- **Logs are the raw material:** without good logs from endpoints, servers, and network devices, there is nothing to detect with.
- **Alert vs incident:** an alert is a signal that something might be wrong; an incident is a confirmed harmful event that needs response. Not every alert becomes an incident.
- **Triage first:** before deep investigation, quickly judge severity, affected asset, and whether the activity is expected or suspicious.
- **Documentation matters:** clear notes on what was checked and decided help the next analyst and show the work was done properly.

## Words I keep revising

- **True positive:** a real malicious or suspicious event.
- **False positive:** an alert triggered by normal activity.
- **Escalation:** passing a case to a senior analyst or incident response team.
- **Playbook:** step-by-step instructions for handling a type of alert.

## My takeaway

SOC work is not only about tools. It is about understanding normal activity well enough to notice what is abnormal, then investigating calmly and writing it down clearly.
