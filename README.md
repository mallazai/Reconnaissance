Reconnaissance v3
Reconnaissance v3 is a professional-grade OSINT and domain profiling dashboard designed for security researchers and CEH candidates. It streamlines passive reconnaissance by aggregating data from 10 essential modules into a single, tabbed interface.

🚀 Key Features
Modular Architecture: Toggle specific reconnaissance modules (DNS, WHOIS, Port Scan, etc.) to match your engagement scope.
Real-Time Progress: Track scan status with a live progress bar and a stats summary grid.
Audit-Ready Output: View results in structured tabs or copy the entire plaintext report for documentation.
CEH Focused: Every module includes CLI equivalents (e.g., nmap, curl, openssl) to bridge the gap between GUI tools and terminal mastery.

Module,Description,Data Source / Method
WHOIS (RDAP),Registrar info and domain timeline.,RDAP Protocol
DNS Lookup,"Full record breakdown (A, AAAA, TXT).",Cloudflare DoH
Subdomains,Certificate transparency log scraping.,crt.sh
Intel (Shodan),Passive port discovery and CVE mapping.,Shodan InternetDB
Geolocation,Physical location and ASN details.,ipapi.co
NSLookup,MX priority and PTR reverse lookups.,Forward/Reverse DNS
Port Scan,"Identifies risky ports (RDP, Telnet, etc.).",Shodan Service Map
HTTP Headers,"Security header audit (CSP, HSTS, etc.).",Web Fingerprinting
Wayback,Historical URL and admin page discovery.,Archive.org
SSL / TLS,Certificate chain and expiry validation.,crt.sh / OpenSSL

🖥️ Usage
Enter a target domain (e.g., tesla.com or scanme.nmap.org).
Select the desired modules from the Dashboard.
Click Run Recon.
Analyze the Stats Summary and export your findings.
Note: This tool is intended for ethical security auditing and educational purposes only. Always ensure you have permission before scanning targets outside of public labs like scanme.nmap.org.

🛠️ Installation
# Clone the repository
git clone https://github.com/your-username/reconnaissance-v3.git
# Navigate to directory
cd reconnaissance-v3
# Install dependencies (if applicable)
npm install # or pip install -r requirements.txt
