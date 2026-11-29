# brunei-arrival-card-autofill

Browser console scripts that reuse information from an existing Brunei E-Arrival Card when creating a new card.

The scripts work by extracting values from the `E-Arrival Cards` Oracle APEX iframe and either filling a new form or
guiding the browser through the existing-card/new-card workflow.

## Scripts

| Script                                | Purpose                                                                                                                     |
|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| `console/00-extract-then-autofill.js` | Run the complete workflow: open an old card, capture its values, close it, open a blank card, and fill the reusable fields. |
| `console/01-extract.js`               | Extract reusable values from an existing card and save them to `window.__arrivalCardCopy`.                                  |
| `console/02-autofill.js`              | Fill a blank card using the values captured by `01-extract.js`.                                                             |

## Recommended workflow

1. Sign in to the Brunei E-Arrival Card portal and open the **E-Arrival Cards** dialog.
2. Open **Developer Tools** in your browser (`F12`) and switch to the **Console** tab.
3. Paste the contents of `console/00-extract-then-autofill.js` to run the automated workflow.
4. Alternatively, for a guided two-step workflow:
    - Open an existing card and paste the contents of `console/01-extract.js`.
    - Open or create a blank card and paste the contents of `console/02-autofill.js`.

All scripts are pasted directly into the browser console. Allow pasting for the current site before running the script.

## What is copied

The scripts copy reusable personal, identity, accommodation, arrival, and departure fields, including:

- Full name and date of birth
- Gender and place of birth
- Nationality and identity document details
- Home address and occupation
- Travel companions and last embarkation
- Accommodation and arrival/departure transport information

Passport expiry and trip dates are handled separately:

- Passport expiry is reused if it is already present in the source card.
- Arrival and departure dates are entered through browser prompts using `DD.MM.YYYY`.
- Departure cannot be earlier than arrival.
- The intended length of stay is calculated from the entered dates.

## Safety

- **Review every field manually before submitting.**
- The scripts rely on field IDs and page text used by the current portal. If the portal layout changes, some fields or
  navigation steps may fail.

## Troubleshooting

Run the scripts in the browser console while the **E-Arrival Cards** dialog is open.

- If extraction reports that it cannot access the iframe, open the existing card view first and make sure the iframe is
  available.
- If autofill reports missing fields, compare `console/02-autofill.js` with the current portal field IDs.
- If `02-autofill.js` reports `__arrivalCardCopy not found`, run `01-extract.js` on an existing card first.
- If the automated script stops, read the browser console for the exact step that failed, then continue the two-step
  workflow manually.
