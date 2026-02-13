# Threat Intelligence Aggregator (Non-AI)

## Description
A Python-based Threat Intelligence Aggregator that collects, parses, normalizes, and correlates Indicators of Compromise (IOCs) from multiple threat feeds.  
The system assigns severity based on cross-feed correlation and generates automated blocklists for defensive security operations.

This project simulates real-world Security Operations Center (SOC) threat intelligence workflows without using AI or machine learning.

## Features
- Multi-feed threat intelligence ingestion
- IOC parsing (IP, domain, URL, hash, email)
- Data normalization and deduplication
- Cross-feed correlation
- Severity classification (Low/Medium/High)
- Automated blocklist generation

## Technologies Used
- Python 3
- Linux
- Regular Expressions (re)
- Collections & datetime modules

## How to Run
Clone repository:
git clone https://github.com/your-username/Threat-Intelligence-Aggregator.git

Go to folder:
cd Threat-Intelligence-Aggregator

Run:
python3 parser.py

## Output
- Correlated threat intelligence
- Severity-based IOC classification
- Generated blocklists (IP, domain, URL, hash)

## Author
Akash Kachare
