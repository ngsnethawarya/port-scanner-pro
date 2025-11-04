# port-scanner-pro

Threaded TCP port scanner for lab use with basic banner grabbing and CSV output.

## Quickstart
```bash
python3 port_scanner.py --host 192.168.1.0/30 --ports 22,80,443 --threads 200 --output results.csv
