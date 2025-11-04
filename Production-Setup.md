
## **Usage-Examples.md**

```markdown
# Usage Examples

## Interactive Mode

The easiest way to use Port-ZiLLA is through the interactive mode:

```bash
portzilla interactive

This launches a user-friendly terminal interface with menus and guided options.

Basic Scanning

Quick Scan (Top 100 Ports)

```bash
portzilla scan 192.168.1.1 --scan-type quick
```

Standard Scan (Top 1000 Ports)

```bash
portzilla scan example.com --scan-type standard
```

Full Scan (All Ports)

```bash
portzilla scan 10.0.0.1 --scan-type full
```

Custom Port Range

```bash
portzilla scan 192.168.1.1 --port-range 1-1000
portzilla scan 192.168.1.1 --port-range 80,443,22,21,25
```

Advanced Scanning

With Specific Thread Count

```bash
portzilla scan 192.168.1.1 --scan-type standard --threads 100
```

Custom Timeout

```bash
portzilla scan 192.168.1.1 --timeout 500  # 500ms timeout
```

Stealth Mode (SYN Scanning)

```bash
sudo portzilla scan 192.168.1.1 --stealth-mode
```

Note: Stealth mode requires root privileges

UDP Scanning

```bash
portzilla scan 192.168.1.1 --udp-scan --port-range 53,161,123
```

Vulnerability Assessment

Scan with Vulnerability Detection

```bash
portzilla scan 192.168.1.1 --vulnerability-scan
```

Vulnerability Scan Only (on existing results)

```bash
portzilla vulnerability --scan-id SCAN_ID_HERE
```

Update Vulnerability Database

```bash
portzilla vulnerability --update-db
```

Output and Export

Save Results to File

```bash
portzilla scan 192.168.1.1 --scan-type quick --output scan-results.json
```

Export in Different Formats

```bash
portzilla export SCAN_ID_HERE --format json
portzilla export SCAN_ID_HERE --format csv
portzilla export SCAN_ID_HERE --format html
portzilla export SCAN_ID_HERE --format pdf
```

Auto-export after scan

```bash
portzilla scan 192.168.1.1 --auto-export --export-format html
```