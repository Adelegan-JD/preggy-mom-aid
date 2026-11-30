# Preggy Mom Aid — Portfolio Overview

> A public-first maternal-health support platform focused on responsible information for women affected by, or at risk of, pre-eclampsia/eclampsia.

**Repository:** https://github.com/Adelegan-JD/preggy-mom-aid  
**Project demo:** https://preggy-mom-aid-ivory.vercel.app

## Product direction

Preggy Mom Aid is being developed to make maternal-health information and support more accessible while keeping clinical and privacy boundaries explicit. The repository describes a patient foundation that is being built toward account access, pregnancy and postpartum journeys, private blood-pressure and symptom logs, appointment organisation, learning resources and private document storage.

## Current readiness

This is an in-development project. The repository explicitly states that merged code does not establish production readiness. Supabase migrations, authentication configuration, private storage policies, deployment and end-to-end security checks must be completed and verified before real patients are invited to enter sensitive health information.

## Architecture

The documented production target uses a Next.js application on Vercel, Supabase Auth, PostgreSQL with row-level security, private storage and an audit/security event pipeline. This is a proposed target architecture, not a claim that all production controls are already deployed.

See [Production Architecture](PRODUCTION_ARCHITECTURE.md) and [Patient Experience Completion Plan](PATIENT_EXPERIENCE_COMPLETION_PLAN.md).

## Safety and privacy commitments

- Not an emergency service; does not diagnose, prescribe or replace professional maternity care.
- No fabricated patient identities, readings, appointments, clinician profiles or hospital listings in production.
- Clinical thresholds, symptom guidance and emergency pathways require approval by qualified Nigerian maternal-health clinicians before clinical use.
- Real patient data collection requires completed privacy, security, access-control and data-protection reviews.
- The public facility directory remains unavailable until entries have verifiable provenance and clear verification labels.

## Demo mode

The repository documents a local mock mode that uses test-only sample data stored in a temporary JSON file. It is disabled in production builds. Consult the root README for the exact local commands and constraints.

## Project status

In development. The live demonstration link is provided for product exploration; it should not be interpreted as evidence of clinical validation, regulatory approval or production readiness.
