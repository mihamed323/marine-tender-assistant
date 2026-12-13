# Marine Tender Assistant

Final project for the Building AI course  
مشروع دورة بناء الذكاء الاصطناعي

## Summary / ملخص

Marine Tender Assistant helps ship repair contractors review Arabic and English tender documents. It extracts deadlines, required documents, and eligibility criteria with page references so a reviewer can verify each item before deciding whether to bid.

## Background

Marine contractors often receive tender notices, specifications, forms, and amendments as separate files. A deadline or mandatory certificate can be buried in a scanned attachment. My motivation comes from working with marine contracting opportunities and wanting to spend less time searching documents and more time assessing whether my team can actually deliver the work.

## How is it used?

A procurement coordinator uploads a tender notice, its attachments, and any amendments. The assistant produces a checklist with the submission deadline and time zone, scope of work, required certificates, bid security, mandatory site visits, and submission instructions. Each entry links to the relevant page. When versions disagree, the assistant shows both entries for review. A coordinator confirms the checklist and asks engineering or finance to verify the requirements relevant to them before the bid team makes a decision.

## Data sources and AI methods

The pilot would use public tender documents where reuse is permitted, synthetic examples, and private company documents only with permission. A bilingual reviewer would label key fields and their source pages. The prototype would combine OCR for scans, retrieval to locate relevant passages, and a language model to extract fields in a fixed schema. Date and currency validation would flag ambiguous values. An item without supporting text would be marked for review.

## Challenges

Poor scans, complex tables, unfamiliar terminology, and contradictory amendments can cause extraction errors. The reviewer remains responsible for confirming deadlines, interpreting contract terms, and deciding whether to bid. The project will keep confidential bids and company records out of the public repository.

## What next?

Start with a bilingual pilot for ship repair tenders. Compare the assistant with manual review on a held-out set of tenders using field accuracy, missed mandatory requirements, correct page references, and review time. Procurement specialists and marine engineers can help refine the checklist before extending it to steel fabrication and industrial maintenance.

## Acknowledgments

Inspired by the Building AI course from the University of Helsinki and MinnaLearn, and by practical work reviewing marine contracting opportunities. This proposal includes no third-party code, datasets, or images.
