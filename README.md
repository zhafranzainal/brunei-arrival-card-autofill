# brunei-arrival-card-autofill

Browser console scripts that reuse information from an existing Brunei E-Arrival Card when creating a new card.

The scripts work by extracting values from the `E-Arrival Cards` Oracle APEX iframe and either filling a new form or
guiding the browser through the existing-card/new-card workflow.

## Why this exists

The portal's **New Travel Card with this ID** button builds its link on the server from a comma-separated list of
values, without escaping them. If a saved home address contains commas, `/` or `&`, the values shift between fields
(address text ends up in the date-of-birth year) and the remainder spills into the URL fragment. The result is a
`400 Bad Request` with the message "Year / Tahun contains special characters", plus a `scrollToAnchor` syntax error in
the browser console.

These scripts avoid that button. They read the old card's view and fill a blank card created with **Create E-Arrival
Card**, setting each field directly instead of passing values through a URL.

## Details of the portal bug

- The page: E-Arrival Cards list (page 3420), the **New Travel Card with this ID** link, which opens page 3422.
- The symptom: `p3422_address_home` is cut at the first comma, `p3422_dob_year` receives address text, and the rest of
  the value list lands in the URL fragment.
- The trigger: commas, `/` or `&` in the saved home address.
- The likely cause: item values are joined into a comma-delimited list without escaping.

## Scripts

| Script                                | Purpose                                                                                                                     |
|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| `console/00-extract-then-autofill.js` | Run the complete workflow: open an old card, capture its values, close it, open a blank card, and fill the reusable fields. |
| `console/01-extract.js`               | Extract reusable values from an existing card and save them to `window.__arrivalCardCopy`.                                  |
| `console/02-autofill.js`              | Fill a blank card using the values captured by `01-extract.js`.                                                             |

## Recommended workflow

1. Sign in to the Brunei E-Arrival Card portal and open the **E-Arrival Cards** dialog.
2. Open **Developer Tools** (`F12`) and switch to the **Console** tab.
3. Read the script, then paste the contents of `console/00-extract-then-autofill.js` to run the automated workflow.
4. Alternatively, use the guided two-step workflow:
    - Open an existing card and paste `console/01-extract.js`.
    - Open a blank card with **Create E-Arrival Card** and paste `console/02-autofill.js`.
5. Review every field before submitting.

All scripts are pasted directly into the browser console. Allow pasting for the current site before running the script.

### How the automated workflow picks a card

`00-extract-then-autofill.js` switches to the **Old E-Arrival Cards** tab and opens the **first** card listed there. It
never uses the Current tab. If the Old tab is empty, the script stops with a timeout. Use the two-step workflow if you
want to copy from a specific card.

## What is copied

The scripts copy reusable personal, identity, accommodation, arrival, and departure fields:

- Full name, date of birth, gender, place of birth
- Nationality, passport number, place of issue, foreign identity card number
- Home address and occupation
- Answers to the yes/no declaration questions
- Purpose of entry, accommodation type and address in Brunei
- Companion counts, last embarkation, immediate destination
- Flight number, vehicle number and ship name for arrival and departure

Passport expiry and trip dates are handled separately:

- Passport expiry is reused if it is present in the source card. Otherwise, you are prompted for it.
- Planned arrival and departure dates are always entered through browser prompts in `DD.MM.YYYY` format.
- Departure cannot be earlier than arrival.
- Intended length of stay is calculated from the two dates and counts both the arrival and departure days.
- Day and month of birth are zero-padded to two digits, as the form requires.

## Safety

- **Review every field manually before submitting.**

## Known limitations

- Tested against portal **Release 1.12.0** (Oracle APEX 24.2.3). The scripts depend on field IDs, page text and element
  selectors from that version and may break if the portal changes.
- The automated script matches on page text: `Old E-Arrival Cards`, `Create E-Arrival Card`, `Batal` / `Cancel`
  and the section heading `Identiti Diri`.
- Date prompts loop until a valid date is entered. If you want to abort, close the prompt flow by reloading the page.
- Fields are reported as filled when the APEX call returns, not after the value is read back. Check the form yourself.
- The field list is duplicated in all three scripts. If the portal changes, update every copy.
- The portal session times out after a period of inactivity. Run the workflow in one sitting.

## Troubleshooting

Run the scripts in the browser console while the **E-Arrival Cards** dialog is open.

- **Cannot access iframe / iframe not found:** open the existing card view first and make sure the dialog is visible.
- **Autofill reports missing fields:** compare the field list in `console/02-autofill.js` with the current portal field
  IDs (right-click a field, **Inspect**, and look at the `id`).
- **`__arrivalCardCopy not found`:** run `01-extract.js` on an existing card first. The value is lost if the page is
  reloaded.
- **400 error or "Year / Tahun contains special characters":** you probably came through **New Travel Card with this
  ID**. Close the dialog and use **Create E-Arrival Card** instead.
- If the automated script stops, read the browser console for the exact step that failed, then continue the two-step
  workflow manually.
