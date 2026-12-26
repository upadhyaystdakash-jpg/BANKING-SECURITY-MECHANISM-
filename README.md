# Stateful Device-Bound Key & Threshold CAPTCHA for Banking Security
1. Problem Statement

Modern digital banking relies heavily on static credentials (passwords, MPINs, TPINs) and SMS OTPs. While convenient, these mechanisms remain vulnerable to:
• Remote Account Takeover: Attackers who phish or steal login credentials can initiate transfers from unauthorized devices.
• Automated Malware & Overlay Attacks: Malicious apps on an infected smartphone can silently trigger money transfers in the background without active human interaction.
• Replay Attacks: Intercepted authorization tokens from one session risk being reused if the underlying cryptographic state does not evolve after every transaction.
At the same time, forcing heavy security checks on every small payment ruins user convenience, while requiring physical bank visits for every phone change creates operational bottlenecks.

2. Proposed Security Flow

This protocol separates account viewing from fund movement using a single-use, evolving device key paired with a threshold-triggered human verification step:
1. Trusted Device Key Provisioning & Biometric Re-Binding
	• During initial onboarding at a bank branch—or during device replacement via verified ATM or Aadhaar biometric authentication—a unique secret cryptographic key is provisioned into the customer's primary device.
	• Only one active key state is valid per account at any given time.
2. Read-Only Fallback on Unverified Devices
	• Before any session begins, the banking app automatically verifies the device's cryptographic key state against the bank's server.
	• If a user logs in from a device without the valid key, the account opens strictly in Read-Only Mode (allowing balance checks and statement downloads, while completely blocking UPI transfers, netbanking payments, and beneficiary additions).
3. Threshold-Based Dynamic CAPTCHA (Transfers > ₹1,000)
	• Small Transactions (≤ ₹1,000): On a key-verified device, everyday micro-payments proceed directly to standard UPI PIN entry with zero extra friction.
	• High-Value Transactions (> ₹1,000) & Beneficiary Changes: The bank generates a fresh, single-use visual CAPTCHA tied to the current cryptographic state of the user's device key. The user must solve this challenge before entering their PIN, proving both device key authenticity and active human presence (blocking automated background malware scripts).
4. Credential Verification & Forward Key Rotation
	• After passing the CAPTCHA check, the user completes standard channel authentication (UPI PIN for UPI; TPIN and OTP for netbanking/beneficiary transfers).
	• Immediately upon transaction authorization, both the client device and the bank server update (ratchet) their cryptographic key state forward. Any previous key state or CAPTCHA challenge becomes permanently invalid, preventing replay attacks.

3. Intended Security Properties

• Kerckhoffs's Principle: The protocol's algorithm can be publicly audited; security depends strictly on the secrecy and continuous rotation of each customer's device-bound key.
• Zero-Transfer Guarantee Without Hardware Key: Stolen passwords or OTPs alone cannot move funds from an attacker's device.
• Bot & Malware Resistance: High-value transfers cannot be silently executed by background scripts without a human solving a fresh, state-dependent challenge.

4. Areas for Cryptographic & Engineering Collaboration

As a Class 12 student focusing on protocol architecture, I am sharing this blueprint for evaluation and implementation by cryptographers and developers, specifically around:
1. Selecting the optimal lightweight key-ratcheting mechanism (such as hash-based or symmetric key evolution) for mobile hardware keystores.
2. Designing safe state-resynchronization rules if network connectivity drops mid-transaction during key rotation.
