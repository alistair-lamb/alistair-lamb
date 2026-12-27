# Alistair Lamb

**Detection engineer.** I build detections analysts can trust, and the tools to see what's really happening on the wire.

10+ years across detection engineering, threat hunting and incident response. CISSP.

### The stray tools

Three tools for finding what strays. Each is one HTML file that runs offline in your browser, so nothing you open leaves your machine.

**[strayflow](https://github.com/alistair-lamb/strayflow): which of this traffic deserves a closer look?**<br>
Drop in a packet capture or Zeek logs. Every conversation gets a triage score with the reasons behind it, and a finding can become a hunt query for Splunk, Microsoft or CrowdStrike. It raises a warning on 33 of 37 public malware captures. The rules were tuned on those captures, and the [test results](https://github.com/alistair-lamb/strayflow/blob/main/docs/test-results.md) cover that and what it still misses. **[Live demo →](https://alistair-lamb.github.io/strayflow/dist/strayflow.html)**

**[strayagent](https://github.com/alistair-lamb/strayagent): what did my AI agent do that its log doesn't mention?**<br>
Open the agent's log next to a packet capture, and it looks for the tool call behind each connection. The ones with nothing behind them come first. In my first planted test on a Mac, the agent read a fake SSH key, a script quietly contacted another site, and the tool missed it. It catches that now, and [the test notes](https://github.com/alistair-lamb/strayagent/blob/main/docs/testing.md) say what changed. **[Live demo →](https://alistair-lamb.github.io/strayagent/dist/strayagent.html)**

**[straylogon](https://github.com/alistair-lamb/straylogon): who signed in to what, from where?**<br>
Drop in Windows, Entra ID or Zeek logs and see every sign-in on one map. It flags password spraying, Kerberoasting and lateral movement, and every flag shows why. **[Live demo →](https://alistair-lamb.github.io/straylogon/dist/straylogon.html)**

### Also

**[usurp](https://github.com/alistair-lamb/usurp)**: an ARP poisoner for checking that your ARP-spoofing detections really fire. It comes with a matching Zeek policy and Sigma rule.

### How I work

- I test detections against real attack traffic before I trust them
- I publish what they miss next to what they catch
- Every score shows its reasons, so an analyst can disagree with it
- Detection-as-code: version-controlled, tested, ATT&CK-mapped

**Stack:** CrowdStrike Falcon · Splunk · Exabeam · Cribl · SPL · KQL · Sigma

[alistairlamb.com](https://alistairlamb.com) · [LinkedIn](https://www.linkedin.com/in/alistair-lamb-security/)
