# Website Blocker by MrMattMCP
A curated DNS filter list for AdGuard Home designed to improve online safety and privacy by blocking a wide range of unwanted and harmful web content.

# Format
AdGuard syntax uses the following formatting excluding the " " marks.
"||example.org^:block access to example.org and all its subdomains";
"@@||example.org^:unblock access to example.org and all its subdomains";
"127.0.0.1 example.org:respond with 127.0.0.1 for example.org (but not for its subdomains)";
"! Here goes a comment.:just a comment";
"# Also a comment.:just a comment";
"/REGEX/:block access to domains matching the specified regular expression".

# What it blocks
Scam and fraudulent websites
Phishing and high-risk domains
Adult and pornography sites
Advertising networks
Tracking and analytics services
Selected unwanted or abusive platforms

# Purpose
This filter aims to create a safer browsing environment by reducing exposure to malicious, intrusive, and inappropriate online content at the DNS level. It is intended for personal or home network use with AdGuard Home or compatible DNS filtering systems.

# Notes
Designed for DNS-level filtering (AdGuard Home compatible)
Does not require browser extensions
Effectiveness depends on network configuration and enforcement of DNS rules
May block some legitimate services if they share infrastructure with blocked categories
