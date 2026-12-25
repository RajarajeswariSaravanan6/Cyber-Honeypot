Cyber-Honeypot: Agentic AI-Powered Interactive Investigation Platform

An authorized, human-in-the-loop Agentic AI Interactive Honeypot built for Cybercrime Law Enforcement agencies to safely engage suspects across messaging platforms and fraudulent websites, extract actionable financial and digital intelligence, correlate cross-platform syndicates, and export tamper-proof, court-admissible evidence dossiers.

🎯 Problem Statement & Operational Need

Cybercrime perpetrators operate across multiple platforms—WhatsApp, Telegram, Instagram, Facebook Messenger, X (Twitter), and fraudulent websites—using concealed identities and rotating mule accounts. Manually engaging suspects across multiple threads to extract payment identifiers, phishing links, and digital footprints is time-consuming and often misses the critical "golden hour" before scammers delete accounts.
Cyber-Honeypot provides a unified, investigator-controlled command center that automates authorized suspect engagement while maintaining strict legal guardrails and chain-of-custody integrity.

🛡️ Supported Cybercrime Categories

The platform dynamically adapts its conversational persona and intelligence extraction pipeline across multiple cybercrime typologies:
• Image Morphing, Sextortion & Online Blackmail: Extracts extortion payment channels (UPI/Bank/Crypto) and threat URLs without sharing sensitive media.
• Data Theft, Phishing & Malware Delivery: Captures malicious domains, phishing links, and APK distribution sources without executing unsafe payloads.
• Digital Arrest & Official Impersonation: Engages fake law-enforcement/customs callers to uncover mule bank accounts and coordinator numbers.
• Online Investment, Trading & Crypto Scams: Extracts multi-layer mule accounts, IFSC codes, and wallet addresses.
• Task-Based Job Scams & Loan App Harassment: Maps recurring payment handles and recovery agent networks.
• Fraudulent E-Commerce Websites: Dynamically navigates varied website layouts, chat widgets, and enquiry forms to extract seller identifiers.

🧠 Multi-Agent AI Architecture

1. Conversation Management Agent:
	• Operates strictly after explicit investigator approval and within defined operational boundaries.
	• Adapts personas dynamically based on crime category and incoming context without relying on rigid scripts.
	• Escalates and pauses immediately if suspect demands cross legal/safety guardrails (e.g., OTPs, real money transfers, video calls).
2. Investigative Information Extraction Agent:
	• Automatically extracts UPI IDs, Bank Account Numbers, IFSC codes, Crypto Wallets, Phone Numbers, Social Handles, and Phishing URLs.
	• Classifies every indicator as Directly Observed, Unverified Claim, or AI-Generated Inference, linked directly to original message IDs and timestamps.
3. Cross-Platform Intelligence Correlation Agent:
	• Continuously cross-references newly extracted indicators against historical cases and active conversations across platforms.
	• Flags potential syndicate links for Investigator Verification (Approve/Reject) without making automated attribution conclusions.
4. Profiling & Evidence Reporting Agent:
	• Builds structured suspect intelligence profiles and generates nodal-officer-ready exports.

⚖️ Law Enforcement Governance & Evidence Integrity

• Human-in-the-Loop Control: Zero autonomous outreach without prior investigator authorization; instant Pause / Manual Takeover at any point.
• Chain of Custody & Raw Preservation: Original incoming/outgoing messages are stored immutably and separated from AI summaries and investigator annotations.
• Tamper-Proof Exports: Generates court-ready PDF Investigation Reports stamped with export timestamps and SHA-256 cryptographic hashes, alongside CSV/XLSX exports for rapid bank/telecom nodal officer action.
• Strict Compliance: Never bypasses CAPTCHAs, authentication barriers, or platform rate limits; stops and logs platform restrictions transparently.

🏗️ Tech Stack

• Frontend / Command Center UI: Python, Streamlit
• Backend & AI Orchestration: Python, Google Gemini API (google-genai)
• Live Platform Connectors:
	• Telegram (python-telegram-bot)
	• Adaptive E-Commerce Browser Automation (Playwright)
	• Modular connector architecture for WhatsApp Cloud API, Instagram Graph API, Messenger, and X
• Database: SQLite / Firebase Firestore
• Evidence & Reporting: fpdf2, hashlib (SHA-256), pandas

🚀 Quick Start & Installation


1. Clone the Repository

bash
git clone https://github.com/<your-username>/Cyber-Honeypot.git
cd Cyber-Honeypot
Use code with caution.

2. Install Dependencies

bash
pip install -r requirements.txt
playwright install chromium
Use code with caution.

3. Configure Environment Variables

Create a .env file in the root directory:
env
GEMINI_API_KEY=your_google_gemini_api_key
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
Use code with caution.

4. Run the Application

bash
streamlit run app.py
Use code with caution.

⚠️ Ethical & Demonstration Notice

This software is developed strictly for authorized cybercrime investigation workflows and hackathon evaluation. All demonstrations must be conducted exclusively using authorized test accounts, consenting participants, and controlled sandbox websites.

📄 License

This project is licensed under the MIT License - see the LICENSE file for details.
