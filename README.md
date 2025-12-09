# ParcelPulse-Automation-
ParcelPulse-Automation-Demo
ParcelPulse — Shipment Exception Automation Demo

ParcelPulse is a workflow automation system that detects shipment exceptions, prioritizes them, and automatically contacts customers via SMS with simple options to resolve issues (Pay difference, Request return, or Connect to an agent).
This demo showcases logic, automation flow, and system integration without requiring any heavy infrastructure.

⭐ Features

Automatic detection of shipment exceptions

Priority scoring (High / Medium / Low)

Auto-generated agent tasks

SMS notifications using Twilio

Customer reply capture (1 = Pay, 2 = Return, 3 = Talk to agent)

Google Sheets integration

Lightweight webhook for SMS responses

Daily summary automation

📌 Demo Architecture
Google Sheets  →  Automation Script  → Twilio SMS → Customer
       ↑                                      ↓
       └────────────── Webhook captures reply ─┘

📄 Google Sheet Structure

Sheet: Shipments

ShipmentID	Tracking	Phone	Status	ExceptionType	DeclaredWeight	ActualWeight	SMSsent	Response	ResolutionStatus
SHIP001	TRK123	+254700000000	EXCEPTION	DELAY	1.2	1.2	—	—	—
SHIP002	TRK124	+254711111111	EXCEPTION	WEIGHT_MISMATCH	2.0	2.7	—	—	—
SHIP003	TRK125	+254722222222	EXCEPTION	NO_TRACKING	0.5	0.5
