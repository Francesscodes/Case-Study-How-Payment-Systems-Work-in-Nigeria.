How Payment Systems Work in Nigeria: A Technical Deep Dive

A DevRel Case Study | April 2026
For developers, fintech engineers, and product teams building financial products in Nigeria

Introduction
Nigeria is Africa's largest economy and one of the most dynamic fintech markets on the continent. With over 200 million people, a young population, and a mobile-first internet culture, 
Nigeria has built a sophisticated, yet sometimes fragmented — payment ecosystem over the last two decades.
For developers and technical teams entering this market, understanding the underlying infrastructure is not optional.
Unlike more mature markets where payment abstraction layers are thick and reliable, building in Nigeria often means reasoning about the rail your transaction runs on,
understanding settlement windows, and designing for intermittent network conditions.
This case study walks through the full stack of Nigerian payment systems: from regulators and central infrastructure, down to the APIs your code will actually call.

The Nigerian Payment Landscape at a Glance

Based on metrics, 56% are Banked population.

40 million+ are Mobile money / wallet users

20+ million transactions Daily NIP transaction volume

₦20–₦30 trillion NIP daily transaction value

250+ Active fintech companies

2.5 million+ POS terminals deployed

Nigeria's payment ecosystem is layered. At the base are central bank rails; on top sit commercial banks; above that are payment processors and fintech aggregators; and at the surface are the consumer-facing apps and APIs developers interact with directly.

Regulatory Infrastructure
Central Bank of Nigeria (CBN)
The Central Bank of Nigeria (CBN) is the apex regulator for all payment systems. Key regulatory instruments include:

Payment System Management Department (PSMD): Oversees all payment system operators.
Payment System Vision 2025: A strategic framework driving cashless Nigeria goals.
CBN Circular on eNaira: Nigeria launched the eNaira, Africa's first CBDC, in October 2021.
Licensing regimes: The CBN issues licenses to Payment Service Banks (PSBs), Mobile Money Operators (MMOs), Payment Solution Service Providers (PSSPs), and Switching and Processing companies.

NIBSS
The Nigeria Inter-Bank Settlement System (NIBSS) is a CBN-backed infrastructure company jointly owned by all licensed banks. 
NIBSS provides the central switching infrastructure that almost every digital payment in Nigeria eventually touches.
NDIC
The Nigeria Deposit Insurance Corporation (NDIC) provides deposit protection and adds a layer of consumer confidence to the ecosystem.

Core Payment Rails
NIBSS (Nigeria Inter-Bank Settlement System)
NIBSS is the backbone. Think of it as the ACH + Fedwire equivalent for Nigeria. It provides:

Central switch for inter-bank transfers
BVN (Bank Verification Number) infrastructure — the national biometric ID tied to all bank accounts
NIN-BVN linkage — Nigerian Identification Number integration
NIBSS eMandates — direct debit authorization infrastructure

Every licensed bank in Nigeria has a direct connection to NIBSS. Fintech companies and PSPs connect either directly (with a switching license) or indirectly through a sponsor bank.
Your App  →  Payment Processor  →  Sponsor Bank  →  NIBSS  →  Destination Bank

NIP (NIBSS Instant Payment) - NIP is the dominant payment rail in Nigeria for consumer and business payments. Launched in 2011, it processes real-time account-to-account transfers 24/7/365.

NIP Flow — Step by Step:
1. Customer initiates transfer on Bank A's app
2. Bank A sends Name Enquiry request to NIBSS
3. NIBSS returns beneficiary name from Bank B's records
4. Customer confirms name and authorizes transfer
5. Bank A debits customer's account
6. Bank A sends NIP credit instruction to NIBSS
7. NIBSS forwards to Bank B
8. Bank B credits beneficiary account
9. Settlement between Bank A and Bank B happens in real-time through NIBSS net positions
10. Notification sent to both parties

Developer Note: When integrating NIP via a payment processor, always implement the name enquiry step. Skipping it increases fraud risk and leads to failed transactions. Name mismatches are a common source of dispute.

NEFT (Nigeria Electronic Funds Transfer) - NEFT is a batch settlement system, similar to ACH in the US. It runs in scheduled cycles (typically multiple windows per business day) and is used for:

Salary disbursements (payroll)
Bulk vendor payments
Lower-value non-urgent transfers

Most developers building consumer-facing apps will interact with NIP, not NEFT directly. NEFT typically shows up via payroll APIs or bulk disbursement SDKs.

RTGS (Real-Time Gross Settlement) - RTGS handles very high-value interbank transfers — typically above ₦10 million — between financial institutions. It is operated by the CBN directly.
Developers rarely touch RTGS directly; it lives in the interbank treasury and correspondent banking layer. However, if you're building treasury management tools or corporate banking integrations, understanding RTGS is important.

Card Payment Infrastructure - Nigeria operates a dual-scheme card environment:

Verve (Local)
Verve is Nigeria's domestic card scheme, operated by Interswitch. It is: The most widely issued card scheme in Nigeria
Supported across all Nigerian POS and ATM infrastructure
Not internationally accepted by default (though some banks issue Verve cards with limited international capability)
Cheaper for merchants in terms of interchange fees compared to international schemes

Visa & Mastercard (International)- Visa and Mastercard cards issued by Nigerian banks work on their global rails, routing through international processors before settling back in Nigeria. 
Key points: Dollar-denominated transactions require a domiciliary account or a virtual dollar card
CBN FX policies significantly impact cross-border card usage (merchants and developers must track policy changes)
International card acceptance requires a CBN-licensed payment processor with international acquiring capability

Card Processing Flow

Cardholder → POS / Online Gateway → Acquirer → Card Scheme (Verve/Visa/MC) → Issuer → Authorization Response
For developers building payment pages:

Use a PCI-DSS compliant gateway (Paystack, Flutterwave, Interswitch, etc.)
Never handle raw card data on your servers — always tokenize
Implement 3DS (3D Secure) / OTP verification — CBN mandates this for card-not-present transactions
Test against all three schemes in staging: Verve, Visa, Mastercard


Mobile Money & USSD Banking

USSD Banking (*737#, *901#, etc.)
USSD (Unstructured Supplementary Service Data) is arguably the most important payment channel in Nigeria for financial inclusion.
It works on any mobile phone, with or without internet access.
Each bank and major fintech operates a short code:
*737# - GTBank
*901# - Access Bank
*894# - First Bank 
*919# - UBA
*822# - Opay

USSD sessions are stateful, menu-driven flows managed between the telco (MTN, Airtel, Glo, 9mobile), the bank's USSD gateway, and the CBN-regulated session infrastructure.
Developer Note: If your product touches underbanked or rural segments, consider integrating USSD fallback flows.
USSD APIs are exposed by some processors; alternatively, partner with a USSD aggregator.

Mobile Money Operators (MMOs)
The CBN introduced PSB (Payment Service Bank) licenses to expand mobile money. Notable players:

MoMo PSB (MTN)
Paga
OPay
PalmPay

MMOs allow users to hold wallets, receive cash-in at agents, send money, and pay bills  without a traditional bank account.

Fintech Payment Processors & Aggregators
This is the layer most developers interact with. Nigerian payment processors sit on top of the NIBSS/bank rails and expose developer-friendly APIs.

Key Players are 
Paystack (Stripe-acquired)- their core offering is payment gateway, transfers, subscriptions and their notable API features are REST API, webhooks, split payments, dedicated virtual accounts
Flutterwave - their core offering is Gateway, remittance, POS and their notable API features are Multi-currency, African coverage, BVN verification
Interswitch / Quickteller - their core offering is Gateway, switching, Verve and their notable API features are Enterprise-grade, wide bank coverage
Moniepoint -  their core offering is Collections, disbursements and their notable API features are Bank transfer collections, reserved accounts
Remita - their core offering is Government/enterprise payments and their notable API features are Bill payments, salary, multi-bank collections

Typical API Integration Pattern
javascript// Example: Initiate a payment with a Nigerian processor (pseudocode)

const response = await fetch('https://api.processor.com/transaction/initialize', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${SECRET_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    email: 'customer@example.com',
    amount: 500000,  // Amount in kobo (₦5,000 = 500000 kobo)
    currency: 'NGN',
    callback_url: 'https://yourapp.com/payment/callback',
    metadata: {
      order_id: 'ORD-12345',
      customer_id: 'USR-789'
    }
  })
});

const { data } = await response.json();
// Redirect customer to data.authorization_url
Critical: Nigerian payment APIs express amounts in kobo (not naira). ₦1 = 100 kobo. This is the single most common developer error. Always validate your amount units.

Open Banking & API-Driven Payments
The CBN issued its Open Banking Regulatory Framework in 2021, enabling:

Account Information Services (AIS): Read bank balances and transaction history with consent
Payment Initiation Services (PIS): Initiate payments directly from bank accounts
Identity Verification: BVN and NIN lookups via authorized APIs

Notable Open Banking Players

Mono — Account linking and financial data APIs
Stitch — Pan-African open banking
Okra — Bank account data aggregation
OnePipe — Banking-as-a-service aggregator

Consent-Driven Account Linking Flow
1. User clicks "Connect your bank" in your app
2. App calls Open Banking provider API to create a link session
3. User is presented with bank selection UI
4. User authenticates with their bank credentials (inside provider's secure widget)
5. User grants consent for specific data/actions
6. Provider returns access token to your app
7. Your app can now read balances, transactions, or initiate payments

A Transaction Walkthrough: End-to-End
Scenario: A user pays ₦15,000 for goods on an e-commerce app using bank transfer.
┌─────────────────────────────────────────────────────────────────┐
│                     END-TO-END TRANSACTION FLOW                  │
│                                                                   │
│  1. Customer selects "Pay with Bank Transfer" at checkout         │
│     App calls Paystack API → Paystack returns virtual account     │
│                                                                   │
│  2. Customer transfers ₦15,000 from their GTBank mobile app      │
│     GTBank → NIP Credit Instruction → NIBSS                      │
│                                                                   │
│  3. NIBSS routes to Paystack's settlement bank (e.g., Wema Bank) │
│     Wema Bank credits Paystack's pooled account                   │
│                                                                   │
│  4. Paystack reconciles the virtual account reference             │
│     Paystack fires a webhook to the merchant's server             │
│                                                                   │
│  5. Merchant server verifies webhook signature                    │
│     Merchant fulfills order                                       │
│                                                                   │
│  6. Settlement: Paystack batches and settles to merchant's        │
│     bank account (T+1 or same-day depending on plan)              │
│                                                                   │
│  Total time to webhook: ~5–15 seconds                             │
│  Total time to merchant settlement: 1–24 hours                    │
└─────────────────────────────────────────────────────────────────┘
Webhook Verification (Never Skip This)
javascript// Always verify webhook signatures
const crypto = require('crypto');

function verifyWebhook(req, secret) {
  const hash = crypto
    .createHmac('sha512', secret)
    .update(JSON.stringify(req.body))
    .digest('hex');

  return hash === req.headers['x-paystack-signature'];
}

app.post('/webhook', express.json(), (req, res) => {
  if (!verifyWebhook(req, process.env.PAYSTACK_SECRET)) {
    return res.status(401).send('Unauthorized');
  }

  const event = req.body;

  if (event.event === 'charge.success') {
    // Fulfill order using event.data.reference
    // Idempotency: check reference hasn't been processed already
  }

  res.status(200).send('OK');
});

Security Architecture
Mandatory Controls for Nigerian Payment Apps

BVN / NIN Verification
CBN mandates identity verification for transaction limits above certain thresholds.
 Most processors expose BVN verification APIs. Users without BVN are restricted to lower transaction tiers.

Transaction Limits & Tiers

Account Tier        Daily Transfer Limit   Requirements
Tier 1 (Basic)        ₦50,000/day           Phone number only
Tier 2              ₦200,000/day           BVN + basic KYC
Tier 3            ₦5,000,000/day          Full KYC + address

OTP / 2FA Requirements
CBN mandates OTP for all card-not-present transactions and for bank transfers above certain amounts. Implement OTP delivery via SMS or in-app push — email OTP alone is insufficient under CBN guidelines.
4. PCI-DSS Compliance
If you handle card data at any point, PCI-DSS compliance is mandatory. In practice: use a hosted payment page or SDK from a PCI-certified processor. Never log or store raw card numbers, CVVs, or expiry dates.
5. Fraud Monitoring Signals
Build or integrate fraud scoring for:

Velocity checks (multiple transactions in short window)
Device fingerprinting
IP geolocation anomalies
BVN/account mismatch patterns


Key Challenges for Developers
Understanding these pain points before you build saves significant debugging time:

1. Transaction Timeouts and "Pending" States - NIP transactions can occasionally hang in a "pending" state, especially during high-volume periods or bank downtime.
Design your system for eventual consistency, not immediate finality. Implement polling with exponential backoff and expose clear status states to users.

 Amount in Kobo - As mentioned: ₦1 = 100 kobo. Amounts in most Nigerian APIs are in the lowest denomination (kobo). 
 A common bug: sending 5000 when you mean ₦5,000, you'll charge ₦50 instead.

 CBN Policy Changes - The CBN issues circulars regularly that change FX limits, transaction caps, and licensing requirements. 
 Maintain a policy monitoring process, especially for apps handling FX or cross-border flows.

Bank Downtime Windows - Nigerian banks undergo scheduled maintenance (typically 12 AM–2 AM or during public holidays). 
Build graceful degradation and communicate downtime windows to users.

 Name Enquiry Failures - Occasionally, NIBSS name enquiry returns errors or mismatched names. Do not hard-block transactions on this; flag for user confirmation instead.

 Webhook Reliability - Not all processors guarantee exactly-once webhook delivery. Build idempotency into your payment processing logic using the transaction reference as a key.

eNaira Integration- The eNaira (CBDC) remains nascent in adoption. Unless specifically required, most developers should avoid building primary flows on eNaira infrastructure until adoption matures.

References & Further Reading

Central Bank of Nigeria — Payment System Policy: https://www.cbn.gov.ng/paymentsystem
NIBSS Official Site: https://nibss-plc.com.ng
Paystack Developer Docs: https://paystack.com/docs
Flutterwave Developer Docs: https://developer.flutterwave.com
Mono Open Banking Docs: https://mono.co/docs
CBN Open Banking Framework (2021): Available via CBN circular portal
EFInA Access to Financial Services in Nigeria Survey (latest edition)
