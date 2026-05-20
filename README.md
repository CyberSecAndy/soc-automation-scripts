# SOC Automation Scripts

Production-grade Python security automation tools demonstrating practical programming skills for security operations. This repository showcases essential analyst scripts that save time and improve effectiveness in daily SOC operations.

## 🎯 Project Overview

**SOC Automation Scripts** demonstrates how to build practical tools that security analysts use daily. These scripts show:

- ✅ Python programming for security tasks
- ✅ API integration and automation
- ✅ Log parsing and data enrichment
- ✅ Threat intelligence integration
- ✅ IOC processing and validation
- ✅ Email analysis and investigation
- ✅ Hash reputation checking
- ✅ PowerShell obfuscation detection

## 📚 What You'll Learn

### Core Programming Concepts (4-6 hours)
- Python fundamentals for security
- Working with APIs and HTTP requests
- JSON and data parsing
- Regular expressions (regex)
- Command-line argument parsing
- Error handling and logging
- Unit testing for security tools
- Code organization and structure

### 7 Essential SOC Scripts (20-30 hours)

#### 1. **IOC Parser** (3-4 hours)
**Purpose**: Parse indicators of compromise from various sources

**Functionality**:
- Extract IOCs from text files
- Validate IOC formats
- Categorize by type (IP, domain, hash, email)
- Remove duplicates
- Export to JSON/CSV
- Integration with SIEM

**Skills Demonstrated**:
- Regex pattern matching
- File I/O operations
- Data validation
- Type detection logic
- JSON export

**Real-World Use**:
- Parse threat intelligence feeds
- Extract IOCs from incident reports
- Prepare bulk uploads to SIEM
- Validate IOC quality

---

#### 2. **Log Parser** (3-4 hours)
**Purpose**: Parse and analyze various log formats

**Functionality**:
- Parse Windows Event Logs (JSON format)
- Parse Syslog messages
- Parse Apache/Nginx web server logs
- Extract key fields
- Filter by event type
- Timeline generation
- Anomaly detection

**Skills Demonstrated**:
- Parsing structured/unstructured data
- JSON and CSV handling
- DateTime manipulation
- Data aggregation
- Statistical analysis

**Real-World Use**:
- Analyze logs outside SIEM
- Parse command-line tool output
- Generate reports
- Find patterns in raw logs

---

#### 3. **Hash Checker** (2-3 hours)
**Purpose**: Check file hashes against threat intelligence

**Functionality**:
- Calculate file hash (MD5, SHA1, SHA256)
- Look up hash on VirusTotal
- Check against local hash database
- Batch processing
- Report generation
- Caching for performance

**Skills Demonstrated**:
- File handling and hashing
- API calls and authentication
- Response parsing
- Error handling
- Performance optimization

**Real-World Use**:
- Verify suspicious files found on systems
- Bulk hash checking
- Identify known malware
- Build hash databases

---

#### 4. **VirusTotal Integration** (3-4 hours)
**Purpose**: Automated threat intelligence enrichment

**Functionality**:
- Submit hashes to VirusTotal
- Query existing submissions
- Extract detection ratios
- Track submission history
- Bulk analysis
- Result caching
- Confidence scoring

**Skills Demonstrated**:
- RESTful API integration
- Rate limiting handling
- JSON response parsing
- Data enrichment workflows
- Persistent data storage

**Real-World Use**:
- Enrich IOCs with malware detections
- Track malware variants
- Verify threat feeds
- Historical analysis

---

#### 5. **Email Header Analyzer** (3-4 hours)
**Purpose**: Analyze email headers for phishing investigation

**Functionality**:
- Parse email headers
- Extract sender information
- Trace routing path (SPF/DKIM/DMARC)
- Identify spoofing attempts
- Extract links and attachments
- Authentication checks
- Reporter generation

**Skills Demonstrated**:
- String parsing and manipulation
- Email protocol understanding
- Authentication validation
- Regular expressions
- Report formatting

**Real-World Use**:
- Investigate phishing emails
- Verify email authentication
- Trace sender information
- Identify compromised accounts
- Generate SOC reports

---

#### 6. **Failed Login Detector** (2-3 hours)
**Purpose**: Analyze failed login attempts for brute force detection

**Functionality**:
- Parse authentication logs
- Identify failed logins
- Detect brute force patterns
- Threshold alerting
- Source IP analysis
- User account analysis
- Timeline generation
- Export for blocking

**Skills Demonstrated**:
- Log parsing automation
- Pattern detection
- Statistical thresholds
- Alert generation
- Actionable reporting

**Real-World Use**:
- Detect ongoing brute force attacks
- Identify compromised accounts
- Track suspicious login sources
- Generate block lists
- Alert security team

---

#### 7. **PowerShell Decoder** (3-4 hours)
**Purpose**: Decode and analyze obfuscated PowerShell commands

**Functionality**:
- Detect Base64 encoding
- Decode multiple layers
- Identify obfuscation techniques
- Extract command patterns
- Highlight suspicious commands
- Generate IOCs from decoded content
- Report suspicious behaviors

**Skills Demonstrated**:
- Encoding/decoding algorithms
- String manipulation
- Pattern recognition
- Base64 handling
- Content analysis

**Real-World Use**:
- Analyze phishing attachments
- Decode malware commands
- Identify suspicious scripts
- Extract payload information
- Generate IOCs

---

## 🏗️ Repository Structure

```
soc-automation-scripts/
│
├── README.md                          (This file)
├── SETUP.md                           (Installation & setup)
├── CONTRIBUTING.md                    (How to contribute)
├── requirements.txt                   (Python dependencies)
├── LICENSE
├── .gitignore
│
├── scripts/
│   │
│   ├── 001-ioc-parser/
│   │   ├── ioc_parser.py             (Main script)
│   │   ├── README.md                 (Usage guide)
│   │   ├── example_iocs.txt          (Sample input)
│   │   ├── output.json               (Sample output)
│   │   └── test_ioc_parser.py        (Unit tests)
│   │
│   ├── 002-log-parser/
│   │   ├── log_parser.py
│   │   ├── README.md
│   │   ├── sample_logs/
│   │   │   ├── windows_events.json
│   │   │   ├── syslog.txt
│   │   │   └── apache_access.log
│   │   └── test_log_parser.py
│   │
│   ├── 003-hash-checker/
│   │   ├── hash_checker.py
│   │   ├── README.md
│   │   ├── sample_hashes.txt
│   │   └── test_hash_checker.py
│   │
│   ├── 004-virustotal-integration/
│   │   ├── virustotal_checker.py
│   │   ├── README.md
│   │   ├── example_hashes.txt
│   │   ├── config.yaml              (API key config)
│   │   └── test_vt_checker.py
│   │
│   ├── 005-email-header-analyzer/
│   │   ├── email_analyzer.py
│   │   ├── README.md
│   │   ├── sample_headers.txt
│   │   └── test_email_analyzer.py
│   │
│   ├── 006-failed-login-detector/
│   │   ├── login_detector.py
│   │   ├── README.md
│   │   ├── sample_auth_logs.txt
│   │   └── test_login_detector.py
│   │
│   └── 007-powershell-decoder/
│       ├── ps_decoder.py
│       ├── README.md
│       ├── sample_encoded.txt
│       └── test_ps_decoder.py
│
├── lib/                               (Shared modules)
│   ├── __init__.py
│   ├── ioc.py                        (IOC parsing utilities)
│   ├── api.py                        (API request helpers)
│   ├── log.py                        (Logging utilities)
│   ├── reporting.py                  (Report generation)
│   └── validation.py                 (Input validation)
│
├── resources/
│   ├── python-basics.md              (Python fundamentals)
│   ├── api-integration.md            (REST API guide)
│   ├── regex-guide.md                (Regular expressions)
│   ├── testing-guide.md              (Unit testing)
│   └── deployment-guide.md           (Running in production)
│
└── examples/
    ├── api-key-config.yaml
    ├── ioc-feed-example.txt
    ├── sample-phishing-email.txt
    └── decoded-powershell.txt
```

## 🚀 Quick Start (30 minutes)

### 1. Install Python & Dependencies
```bash
# Verify Python 3.8+
python3 --version

# Clone repository
git clone https://github.com/CyberSecAndy/soc-automation-scripts.git
cd soc-automation-scripts

# Install dependencies
pip install -r requirements.txt
```

### 2. Run Your First Script
```bash
# IOC Parser example
python3 scripts/001-ioc-parser/ioc_parser.py --input example_iocs.txt --output output.json

# Hash Checker example
python3 scripts/003-hash-checker/hash_checker.py --file sample_hashes.txt
```

### 3. Review the Output
- Check generated JSON/CSV files
- Verify parsing accuracy
- Understand data structures

### 4. Explore Individual Scripts
- Start with IOC Parser (simplest)
- Progress to VirusTotal (more complex API work)
- Study PowerShell Decoder (advanced patterns)

### 5. Customize for Your Environment
- Update API keys
- Adjust thresholds
- Integrate with your SIEM
- Schedule with cron/Task Scheduler

## 📖 Learning Path

### Beginner (First Week)
1. Read SETUP.md (installation)
2. Study IOC Parser (basic concepts)
3. Run Hash Checker script
4. Understand output formats
5. Read unit tests to learn code patterns

### Intermediate (Second Week)
1. Study Log Parser (complex parsing)
2. Learn API integration (VirusTotal script)
3. Practice: Modify scripts for your logs
4. Create: Simple script combining 2-3 functions
5. Test: Write unit tests for your code

### Advanced (Third+ Weeks)
1. Study Email Header Analyzer (complex validation)
2. Learn: PowerShell Decoder patterns
3. Create: Custom script for your environment
4. Integrate: With your SIEM/ticketing system
5. Deploy: Schedule scripts in production

## 💻 Sample Usage

### IOC Parser
```bash
python3 scripts/001-ioc-parser/ioc_parser.py \
  --input threat_feed.txt \
  --output iocs.json \
  --validate
```

**Input**: Text file with mixed IOCs  
**Output**: JSON with typed and validated IOCs

### Hash Checker
```bash
python3 scripts/003-hash-checker/hash_checker.py \
  --file suspicious_hashes.txt \
  --database /path/to/malware_hashes.db \
  --report report.csv
```

### Email Header Analyzer
```bash
python3 scripts/005-email-header-analyzer/email_analyzer.py \
  --input phishing_email.txt \
  --report investigation.txt \
  --check-authentication
```

### PowerShell Decoder
```bash
python3 scripts/007-powershell-decoder/ps_decoder.py \
  --input encoded_command.txt \
  --decode \
  --output decoded.txt \
  --extract-iocs
```

## 🎯 Key Concepts

### API Integration
- **Authentication**: API keys, OAuth, credentials
- **Rate Limiting**: Handling request throttling
- **Error Handling**: Graceful failure handling
- **Response Parsing**: JSON/XML extraction
- **Caching**: Reducing API calls

### Data Processing
- **Regex Patterns**: Complex string matching
- **JSON/CSV**: Structured data handling
- **Encoding**: Base64, hex, Unicode
- **Validation**: Input and output verification
- **Aggregation**: Combining multiple data sources

### Security Best Practices
- **API Key Management**: Secure credential storage
- **Input Validation**: Prevent injection attacks
- **Error Messages**: Don't leak sensitive data
- **Logging**: Audit trail for compliance
- **Permissions**: Run with minimal privileges

## 🛠️ Tools & Technologies

### Python Libraries Used
- **requests** - HTTP requests and APIs
- **json** - JSON parsing
- **csv** - CSV file handling
- **re** - Regular expressions
- **argparse** - Command-line arguments
- **logging** - Logging framework
- **unittest** - Unit testing
- **base64** - Encoding/decoding
- **hashlib** - File hashing
- **yaml** - Configuration files

### External APIs
- **VirusTotal** - https://www.virustotal.com/api/
- **AlienVault OTX** - https://otx.alienvault.com/api/
- **URLhaus** - https://urlhaus-api.abuse.ch/
- **Have I Been Pwned** - https://haveibeenpwned.com/api/v3

### Development Tools
- **pytest** - Testing framework
- **flake8** - Code linting
- **black** - Code formatting
- **VS Code** - Recommended editor

## 📚 Resources & References

### Python Learning
- **Python Official Docs** - https://docs.python.org/3/
- **Real Python** - https://realpython.com/
- **Automate Boring Stuff** - https://automatetheboringstuff.com/

### Security Automation
- **SANS Python for Pentesters** - Python security course
- **Hacker101** - Free security training
- **TryHackMe** - Hands-on security challenges

### API Documentation
- **VirusTotal API** - https://developers.virustotal.com/
- **Shodan API** - https://shodan.io/api
- **Censys API** - https://censys.io/

## ❓ Frequently Asked Questions

### Q: Do I need to know Python to use these scripts?
**A**: No! Scripts are ready to use. But understanding Python helps you customize them.

### Q: How do I get API keys?
**A**: 
- **VirusTotal** - Free account at virustotal.com
- **AlienVault OTX** - Free account at otx.alienvault.com
- See SETUP.md for detailed instructions

### Q: Can I run these in my production environment?
**A**: Yes, but:
1. Test thoroughly first
2. Review API rate limits
3. Secure API keys (use environment variables)
4. Schedule carefully (avoid peak hours)
5. Monitor execution logs

### Q: How do I handle API rate limits?
**A**: 
- Add `time.sleep()` between requests
- Implement request queue
- Cache results locally
- Use paid API tier if needed
- See VirusTotal script for example

### Q: What Python version do I need?
**A**: Python 3.8 or higher. Check with `python3 --version`

### Q: How do I schedule scripts?
**A**: 
- **Linux/Mac**: Use `cron` (see crontab examples)
- **Windows**: Use Task Scheduler
- **Container**: Use Docker for consistency
- **Cloud**: Use serverless functions (Lambda, Cloud Functions)

## 🎓 Advanced Topics

### Extending Scripts
- Add new IOC types
- Support additional APIs
- Custom parsing rules
- Advanced reporting
- Machine learning integration

### Automation Workflows
- SIEM integration APIs
- Ticketing system automation
- Slack/email notifications
- Automated remediation
- Dashboard updates

### Production Deployment
- Docker containerization
- Kubernetes orchestration
- Error handling and recovery
- Monitoring and alerting
- Centralized logging

## 📈 Portfolio Impact

This project demonstrates:
- 🔴 **Python Programming** - Real security automation code
- 🔴 **API Integration** - Working with real-world APIs
- 🔴 **Data Processing** - Complex data parsing and manipulation
- 🔴 **Problem Solving** - Practical automation solutions
- 🔴 **Code Quality** - Well-tested, documented code

## 📞 Support & Troubleshooting

### ImportError: No module named 'requests'
```bash
pip install -r requirements.txt
```

### API Key Not Found
1. Check config.yaml exists
2. Verify API key is correct
3. Use environment variables (see SETUP.md)
4. Check file permissions

### Script Running Slowly
- Verify internet connection
- Check API rate limits
- Review logging verbosity
- Cache results locally
- Use batch processing

### Regex Pattern Not Matching
1. Test pattern at regex101.com
2. Verify escape sequences
3. Check input format
4. Add debug logging
5. Review test cases

## 🤝 Contributing

To contribute new scripts or improvements:

1. Fork the repository
2. Create feature branch
3. Write code following style guide
4. Add unit tests
5. Write documentation
6. Submit pull request

See **CONTRIBUTING.md** for detailed guidelines.

## 📄 License

This project is licensed under the **MIT License** - see LICENSE file for details.

## 🚀 Next Steps

1. **Read SETUP.md** - Install and configure
2. **Start with IOC Parser** - Simplest script
3. **Get API keys** - VirusTotal and others
4. **Run all scripts** - Understand functionality
5. **Customize for your environment** - Adapt to your needs
6. **Contribute improvements** - Share your enhancements

---

## 📊 Project Statistics

- **Total Scripts**: 7 essential SOC tools
- **Python Lines of Code**: 2000+ lines
- **Unit Tests**: 50+ test cases
- **API Integrations**: 3+ external APIs
- **Learning Time**: 20-30 hours for complete mastery
- **Difficulty Level**: Beginner to Intermediate
- **Prerequisites**: Basic Python knowledge helpful but not required

---

**Status**: 🟢 Production Ready  
**Last Updated**: 2026-05-20  
**Maintained By**: CyberSecAndy  

**Start Automating Your SOC! 🚀**

Begin with [SETUP.md](SETUP.md) →