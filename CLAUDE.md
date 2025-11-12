# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains the specification for **Ideia Bus Broker** - an automated vehicle rental quotation platform designed for both passenger and freight transportation services. The system automates the entire process from initial quote request to final confirmation and payment.

## Project Status

Currently in the planning/specification phase. The main document [Ideia-BusBroker.md](Ideia-BusBroker.md) contains the complete functional specification in Portuguese.

## Key System Components

### 1. Frontend (Customer-facing)
- Multi-step responsive web form for quote requests
- AI-powered instant pricing (3 options)
- Google OAuth and Email/Password authentication
- PDF proposal generation
- Personal dashboard for booking tracking

### 2. Backend CRM (Operator-facing)
- Request management with state system
- Customer module with complete history
- Supplier management (pricing, conditions, activation)
- Automated email notifications
- Advanced filtering and search capabilities

### 3. Administration
- Excel upload for pricing tables
- Business margin management
- Complete business flow monitoring

## Request State Flow

```
RESERVA → CONFIRMADO → PAGO → EXECUTADO
```

- **RESERVA**: Initial request submitted by customer
- **CONFIRMADO**: Operator validates conditions and supplier
- **PAGO**: Payment confirmed
- **EXECUTADO**: Service completed

## Technical Architecture Considerations

### Required Integrations
- **Authentication**: Google OAuth + Email/Password
- **Payments**: Online payment gateway
- **Email**: Transactional email system
- **AI**: Pricing calculation engine
- **Storage**: PDF generation and storage
- **Import/Export**: Excel upload functionality

### Form Implementation Notes
The customer form is a 3-step progressive disclosure form:
1. **Step 1**: Trip details (dates, locations, transport type)
2. **Step 2**: Budget details and price selection
3. **Step 3**: Personal data and account creation

## Development Guidelines

When implementing this system, consider:

1. The form should maintain state between steps and validate in real-time
2. The CRM needs robust filtering and state management capabilities
3. Automated notifications are critical at each state transition
4. The AI pricing engine must consider both company conditions and supplier pricing
5. All customer interactions should be tracked for history and analytics

## Language Note

The project specification and user interface are in Portuguese (PT-PT). Maintain consistency with Portuguese terminology throughout the implementation.