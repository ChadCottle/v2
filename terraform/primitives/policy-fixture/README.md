# Lab 3-3: Rego compliance policies, tests and evidence  

### What I did  

I built a terraform baseline with one fully compliant bucket and another that was missing CMEK \[SC-28\], a firewall with SSH open to the Internet and a bucket that was publicly enabled \[AC-3\] and a bucket with missing labels \[CM-6\].  

As expected, the OPA test ran $\color{red}{\textbf{\textsf{red}}}$.  

I made the changes and the OPA test returned empty sets.  

I then captured all evidence.  

