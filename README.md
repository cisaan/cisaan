# Zeeshan Nasir

### Graduate Technology Engineer · MSc Artificial Intelligence

I build practical software, data and security tools with Python, SQL, APIs and automation. My work turns real operational problems into clear, tested and documented applications, with careful attention to privacy, reliability and responsible use.

## Latest project update: What changes when a video is re-exported?

The AI Video Forensics Toolkit now includes a controlled comparison of five synthetic video files: an original, an exact copy, a container-only remux, a same-resolution re-encode and a resized re-export.

- **What changed:** The exact copy retained its SHA-256 hash. The remux changed the hash without changing the file size, dimensions or decoded-frame records. The same-resolution re-encode changed the decoded-frame records.
- **AI research extension:** A separate Python evaluator measures changes in false-positive and false-negative rates using supplied, labelled detector scores. All 11 local unit tests passed; no actual detector accuracy is claimed yet.
- **Who benefits:** Students and junior analysts can reproduce the results and practise distinguishing file integrity, observable video differences and AI classification without using sensitive footage.
- **Main challenge:** Neither a hash difference nor a detector score establishes authenticity. A credible detector comparison needs verified labels, a fixed threshold and representative test data.

[Extended experiment, results and reproduction instructions](https://github.com/cisaan/ai-video-forensics-toolkit/blob/docs/synthetic-reexport-demo/docs/reexport-demo/extended-experiment.md)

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
