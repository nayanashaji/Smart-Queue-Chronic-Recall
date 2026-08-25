# Smart Queue & Chronic Recall System

## Overview

The **Smart Queue & Chronic Recall System** is a B2B SaaS solution designed for clinics.

It solves two major problems:

1. Unpredictable patient waiting times
2. Missed chronic-care follow-ups

The system connects appointment booking, live queue management, doctor consultations, and follow-up reminders into one workflow.

---

## The Problem

### 1. Unpredictable Waiting

In many clinics, patients receive a fixed appointment slot or token number but do not know when they will actually see the doctor.

For example:

- Patient 1 → 10:00
- Patient 2 → 10:15
- Patient 3 → 10:30

If Patient 1 takes longer than expected, every patient after them gets delayed.

This creates a frustrating situation where a patient may arrive at the clinic at their scheduled appointment time, only to discover that the doctor is already delayed by one or two hours.

The patient then has to sit in the clinic and wait, even though their actual consultation time is much later.

### 2. No-Shows and Changing Queues

Patients may book an appointment but fail to arrive.

Walk-in and emergency patients can also change the planned queue.

Reception staff and nurses often have to manually monitor these changes, answer patient questions, manage tokens, and coordinate the queue.

This takes time away from other important clinic tasks.

### 3. Missed Follow-Ups

Chronic-care patients often need regular follow-up visits.

Patients may forget their follow-up date, while clinics may have to depend on manual reminders.

This can result in missed follow-ups and gaps in care.

---

## The Solution

The system creates a **LIVE, ADAPTIVE QUEUE**.

Instead of giving patients a fixed appointment time, the system provides an approximate consultation time.

For example:

> **Approximate consultation: 10:20 – 10:30**

The patient does not necessarily have to arrive at the clinic hours before their actual consultation.

They can monitor their approximate position and arrive closer to when they are likely to be seen.

If the doctor finishes early, the estimated time can move earlier.

If a consultation takes longer, the estimated time can move later.

This means patients are not forced to spend hours sitting in the clinic simply because their original appointment slot was delayed.

---

## How This Helps the Clinic

The system also reduces the amount of manual queue management required from reception staff and nurses.

Instead of constantly:

- Checking who has arrived
- Calling patients
- Answering "How long will I have to wait?"
- Manually rearranging the queue
- Tracking no-shows
- Informing patients about delays

the system handles much of this automatically.

This frees reception staff and nurses to focus on other important clinic tasks and patient care.

---

## Patient Side

The patient can:

- Choose a doctor
- Join the queue
- Receive a token number
- See the approximate consultation time
- See how many people are ahead
- Optionally enter symptoms
- Confirm arrival

The patient dashboard is kept simple so that the user does not have to deal with unnecessary information.

---

## Symptoms

Patients can optionally enter their symptoms after selecting a slot.

For example:

> "Fever and cough"

Symptoms can be used to improve consultation-time estimation.

The information is optional, so patients can still book without providing symptoms.

A privacy disclaimer explains why the information is being collected.

---

## Arrival Confirmation

Before the approximate consultation time, the patient is asked to confirm their arrival.

If the patient confirms:

**WAITING → ARRIVED**

If the patient does not confirm within the allowed period:

**WAITING → NO-SHOW**

The queue can then move forward instead of leaving an empty position.

---

## Clinic Dashboard

The clinic gets a separate queue for every doctor.

Example:

```text
DR. ANANYA
P01 – Consulting
P02 – Arrived
P03 – Waiting
P04 – Waiting

DR. RAHUL
P05 – Consulting
P06 – Waiting
P07 – Waiting
```

This allows reception staff to monitor all doctors and manage the queues in real time without manually tracking every patient.

---

## Doctor Dashboard

The doctor gets a separate dashboard focused only on their consultations.

The doctor can see:

- Current patient
- Patient name
- Token number
- Symptoms
- Approximate consultation time
- Next patients
- Their symptoms
- Their approximate consultation times

The doctor can click:

> **FINISH CONSULTATION**

After the consultation:

**CURRENT PATIENT → COMPLETED**

The next patient can then be called.

The doctor controls when a consultation is finished. The fake clock does not automatically end the consultation.

---

## Live Queue

The patient, clinic and doctor dashboards are connected to the same queue.

The basic flow is:

```text
PATIENT
   ↓
SHARED LIVE QUEUE
   ↓
CLINIC DASHBOARD
   ↓
DOCTOR DASHBOARD
```

When the doctor finishes a consultation, the queue updates and the other dashboards reflect the change.

---

## Approximate Time

The system does not treat the consultation time as a fixed promise.

Instead, it estimates the patient's position based on:

- Current queue
- Patients ahead
- Current consultation
- Expected consultation duration
- No-shows
- Queue changes

The estimate changes when something meaningful happens in the queue.

For example:

Before:

```text
Patient A → 10:20–10:30
Patient B → 10:30–10:40
Patient C → 10:40–10:50
```

If Patient A finishes early:

```text
Patient B → 10:25–10:35
Patient C → 10:35–10:45
```

---

## Demo Clock

The prototype uses an accelerated fake clock.

**1 real second = 1 fake minute.**

This allows the demonstration of:

- Arrival confirmation
- Queue movement
- Consultation duration
- No-shows
- Changing estimated times

without waiting for real hours.

---

## Chronic Recall

The system also manages what happens after the consultation.

For a chronic-care patient:

```text
CONSULTATION
      ↓
FOLLOW-UP DATE
      ↓
REMINDER
      ↓
PATIENT BOOKS AGAIN
      ↓
PATIENT JOINS QUEUE
```

This connects the patient's current visit with their future follow-up.

---

## Complete Workflow

```text
BOOK
  ↓
JOIN QUEUE
  ↓
GET APPROXIMATE TIME
  ↓
MONITOR QUEUE
  ↓
ARRIVE CLOSER TO CONSULTATION
  ↓
CONFIRM ARRIVAL
  ↓
CONSULTATION
  ↓
FINISH CONSULTATION
  ↓
FOLLOW-UP REMINDER
  ↓
REBOOK
```

---

## Key Benefits

### For Patients

- Less unnecessary waiting at the clinic
- Better idea of when they will actually be seen
- No need to sit in the clinic for hours because of unexpected delays
- Live visibility of their queue position
- Simple booking and arrival confirmation

### For Clinics

- Less manual queue management
- Fewer interruptions for reception staff
- Less time spent answering waiting-time questions
- Easier handling of no-shows and walk-ins
- Better visibility of every doctor's queue
- Frees reception staff and nurses to focus on other important tasks and patient care
- Better chronic-care follow-up management

---

## Business Model

The system is designed as a **B2B SaaS product**.

The clinic is the paying customer.

Clinics can subscribe to the system to access:

- Queue management
- Doctor dashboard
- Clinic dashboard
- Patient booking
- Notifications
- Chronic-care recall
- Analytics

Patients use the system as part of the clinic's service.

---

## Why This System?

Traditional appointment systems mainly answer:

> "When is my appointment?"

This system focuses on:

> **"When am I actually likely to be seen?"**

Instead of forcing patients to arrive at a fixed time and potentially wait for hours because of delays, the system gives them a live estimate that adapts to what is actually happening in the clinic.

At the same time, it reduces the manual work required from reception staff and nurses.

The goal is simple:

**LESS UNCERTAINTY FOR PATIENTS.**

**LESS MANUAL WORK FOR CLINICS.**

**BETTER FOLLOW-UP FOR CHRONIC PATIENTS.**

---

## In One Sentence

> A smart clinic system that manages live, adaptive patient queues so patients spend less time unnecessarily waiting at the clinic, while freeing clinic staff to focus on patient care and helping chronic-care patients return for their follow-ups.
