# Zeeshan Nasir

### Graduate Technology Engineer · MSc Artificial Intelligence

I build practical software, data and security tools with Python, SQL, APIs and automation. My work turns real operational problems into clear, tested and documented applications, with careful attention to privacy, reliability and responsible use.

## Latest project update: What changes when a video is re-exported?

I added a reproducible demo to the AI Video Forensics Toolkit, using a synthetic test clip, an exact copy as a control, and a resized, re-encoded export. The toolkit code stayed the same; the update adds sample clips, a script to recreate them, and the recorded results.

- **What changed:** The exact copy kept the same SHA-256 hash. The re-export had a different hash, a smaller file size, and a lower resolution (320 × 240 → 240 × 180).
- **Who can use it:** Students and junior analysts can rerun the comparison to practise checking file integrity and reporting observable differences without using sensitive footage.
- **Main challenge:** A changed hash tells you the files aren’t byte-for-byte identical. It doesn’t tell you why they differ or prove tampering, authenticity, or AI generation.

[Run the demo and see the results](https://github.com/cisaan/ai-video-forensics-toolkit/tree/docs/synthetic-reexport-demo/docs/reexport-demo)

## Core capabilities

- **Software and data:** Python, SQL, SQLite, REST APIs, data cleaning and structured reporting
- **Dashboards and applications:** JavaScript, Chart.js, HTML/CSS, PyQt and browser-based visualisation
- **Engineering and delivery:** Git/GitHub, Linux, Bash, YAML, testing, debugging, GitHub Actions and CI/CD
- **AI and security:** machine learning, explainability, AI planning, digital forensics and privacy-conscious design

## Featured projects

| Project | What it demonstrates |
| --- | --- |
| [Explainable Phishing-URL Classifier](https://github.com/cisaan/explainable-phishing-url-classifier) | Offline Python classifier using transparent URL-syntax features and a Bernoulli Naive Bayes baseline, with JSON output, white-box and black-box tests, and passing GitHub Actions CI. |
| [AI Video Forensics Toolkit](https://github.com/cisaan/ai-video-forensics-toolkit) | Responsible metadata, timestamp and SHA-256 file-integrity inspection with reproducible JSON and Markdown evidence reports. |
| [UK Sponsor Tool](https://github.com/cisaan/uk-sponsor-tool) · [Live tool](https://zeeshan.cisaan.workers.dev/visa-sponsor) | Python pipeline that processes the UK Home Office sponsor register and publishes refreshed data through GitHub Actions. |
| [CVE Vulnerability Dashboard](https://zeeshan.cisaan.workers.dev/cve-dashboard) | Combines NVD and EPSS data through APIs to support vulnerability prioritisation by severity, likelihood and vendor. |
| [UK Salary Checker](https://zeeshan.cisaan.workers.dev/salary-checker) | Dashboard using ONS salary data, regional filtering, take-home-pay calculations and trend visualisation. |
| [Digital Occurrence Book](https://github.com/cisaan/D-O-B-Digital) | Python/PyQt application with structured SQLite records and automated PDF reporting. |

## How I work

I start with a real user, security or data problem, make the data flow explicit, test the important behaviour, document limitations and build something another person can run and understand.

## Current focus

I am developing deeper practical skills across software engineering, secure automation, data pipelines and explainable AI while completing an MSc in Artificial Intelligence.

## Connect

- [Portfolio](https://zeeshan.cisaan.workers.dev)
- [LinkedIn](https://www.linkedin.com/in/zeeshannasir-/)
- GitHub: [@cisaan](https://github.com/cisaan)
