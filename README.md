# Change Request to FRD: Flipkart delivery address change (Day 8)

A Business Analyst practice case from my daily LinkedIn challenge (Day 8).

**The case:** Flipkart already lets a customer change the delivery address after ordering, but the option hides behind an unlabelled ">" arrow and the confirmation popup shows no delivery date or price. The change request makes the option visible and customer-friendly: a clear "Change" link, the new delivery date and any extra charge before confirming, and a block on pincodes that cannot be delivered to.

## What is in this repo

| Path | What it is |
| --- | --- |
| `docs/FRD_Change_Delivery_Address_Flipkart.docx` | The FRD (Word). Sections: scope, systems impacted, assumptions, As-Is, To-Be, requirements by screen, open questions |
| `docs/FRD_Change_Delivery_Address_Flipkart.md` | Same FRD in Markdown for reading on GitHub |
| `images/to-be-flow.png` | To-Be process flow diagram |
| `carousel/Day8_ChangeRequest_FRD_Carousel.pdf` | 15-slide LinkedIn carousel (PDF) |
| `carousel/Day8_ChangeRequest_FRD_Carousel.pptx` | Same carousel, editable |
| `linkedin/caption.md` | LinkedIn post caption |

## How the FRD is written

- Every requirement is one behaviour, written as "System shall..." and tagged **(Existing)** if seen on the live site or **(New)** if this change request adds it.
- Each screen has a data-field table, a validation list (pass and fail) and an error message table.
- 12 open questions are logged with a suggested owner.

## Honest notes

- Built from my own test order, website only. The mobile app and prepaid orders were not tested.
- The price rules, error message wording and change limits are my proposals, not Flipkart's.
- Character limits marked "To be tested" still need to be checked on the live form.
- Hypothetical Business Analyst role for learning. Not affiliated with Flipkart.
- No screenshots of real orders or addresses are included.

Author: Khushi Singh ([LinkedIn](https://www.linkedin.com/in/khushi-singh-95017427a/) | [GitHub](https://github.com/Khushi388-ai))
