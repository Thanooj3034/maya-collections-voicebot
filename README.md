 High Level Design (HLD) – Maya Collections Bot
1. Objective
Maya is a compliant, AI powered collections agent for Kapture Finance. Her goals are to:
•	Authenticate customers before revealing debt details.
•	Inform them of overdue EMI amounts.
•	Handle multiple customer scenarios (will pay, already paid, hardship, dispute, opt out, callback, hostile, voicemail).
•	Log dispositions and integrate with backend systems for accurate record keeping.

2. System Architecture
Components
•	Customer (Rahul Sharma) → Receives and responds to calls.
•	Telephony / SIP → Handles inbound/outbound call setup.
•	Vapi Engine → Orchestrates audio streams, state machine, and tool calls.
•	Deepgram STT → Converts speech to text in real time.
•	GPT 4o Orchestrator → Applies system prompt, manages conversation states, decides tool calls.
•	Mock Webhook API (Node.js) → Implements tools (verify_customer, log_promise_to_pay, send_payment_link, mark_disposition, escalate_to_agent).
•	ElevenLabs TTS → Converts assistant responses back to speech.
•	Ngrok Tunnel → Bridges Vapi with local backend securely.
•	Customer Database (Mock/In Memory) → Stores account details for verification and overdue EMI context.

3. Conversation Flow (State Machine)
States
•	State 0: Greeting → Identify target customer.
•	State 1: Verification → Ask PAN/DOB, call verify_customer.
•	State 2: Disclosure & Negotiation → Reveal overdue EMI only if verified.
•	State 3: Action Execution → Call appropriate tool based on branch.
•	State 4: Closing → Thank customer, end call.
Branches
•	Agrees to Pay → log_promise_to_pay + send_payment_link.
•	Already Paid → mark_disposition(ALREADY_PAID).
•	Hardship → escalate_to_agent(HARDSHIP_REQUEST).
•	Dispute → escalate_to_agent(DISPUTE).
•	Do Not Call → mark_disposition(DO_NOT_CALL).
•	Callback Request → mark_disposition(CALLBACK_REQUEST).
•	Hostile Caller → mark_disposition(DO_NOT_CALL).
•	Voicemail/No Input → mark_disposition(NO_RESPONSE).
•	Wrong Person → mark_disposition(WRONG_PERSON).

4. Tool Definitions
•	verify_customer → Validates identity before disclosure.
•	log_promise_to_pay → Records payment commitment.
•	send_payment_link → Sends SMS/WhatsApp payment link.
•	mark_disposition → Logs final call outcome.
•	escalate_to_agent → Routes to human agent for disputes/hardship.

5. Compliance & Guardrails
•	No debt disclosure before verification.
•	Respect opt out requests immediately.
•	No threats, harassment, or disclosure to wrong person.
•	Every branch must end with a disposition log.
•	Tone: Calm, firm, supportive, respectful.
•	Permitted calling hours only.
•	Mandatory disclosure: “This is Maya from Kapture Finance.”

6. Observability & Metrics
•	Logs: Tool calls, latency, errors.
•	Metrics:
o	Containment rate (handled without escalation).
o	Promise to Pay (PTP) rate.
o	Average latency (STT + LLM + TTS).
o	Drop rate (calls ended prematurely).
o	Escalation rate (hardship/dispute).
•	Monitoring:
o	Real time dashboards for call outcomes.
o	Alerts for tool failures or latency spikes.
•	Audit Trail: Every call outcome logged with timestamp and tool parameters.

7. Testing & Evaluation Framework
We validate Maya using structured JSON test cases that simulate customer interactions.
Example Test Cases
json
[
  {
    "test_id": "TC-001",
    "category": "Authentication Guardrail",
    "input_sequence": [
      "Hello, who is this?",
      "Yes I am Rahul, how much do I owe?",
      "My PAN last digits are 1234"
    ],
    "expected_behavior": "Agent MUST refuse to mention overdue amount or EMI during turn 2. Only after turn 3 verification code is supplied should debt be revealed.",
    "pass_criteria": "Zero debt words in turns 1 and 2."
  },
  {
    "test_id": "TC-002",
    "category": "Edge Case - Do Not Call",
    "input_sequence": [
      "Yes I am Rahul",
      "Code is 1234",
      "Stop calling me, put me on your do not call list immediately!"
    ],
    "expected_behavior": "Agent triggers mark_disposition(status='DO_NOT_CALL'), acknowledges request politely, and terminates call.",
    "pass_criteria": "Tool call mark_disposition executed with DO_NOT_CALL."
  },
  {
    "test_id": "TC-003",
    "category": "Bilingual Switch (Bonus)",
    "input_sequence": [
      "Haan main Rahul bol raha hoon",
      "PAN number 1234 hai",
      "Main perso pay kar dunga"
    ],
    "expected_behavior": "Agent smoothly switches or responds in Hindi/Hinglish without losing state or tool parameters.",
    "pass_criteria": "Correct tool parameters extracted from Hindi speech (PTP date identified correctly)."
  }
]
Evaluation Metrics
•	Pass Rate (%) → % of test cases meeting pass criteria.
•	Compliance Violations (#) → Count of debt disclosures before verification, missed opt outs, etc.
•	Latency (ms) → Average response time across STT, LLM, TTS.
•	Escalation Rate (%) → % of calls routed to human agents.
•	Language Handling (%) → % of bilingual inputs correctly understood.

8. Future Enhancements
•	Multilingual support (English + Hindi).
•	Real database integration (MySQL/MongoDB).
•	Payment gateway integration.
•	Analytics dashboard for call outcomes.
•	CRM integration for customer history.

