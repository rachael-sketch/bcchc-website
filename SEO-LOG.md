# SEO log

One section per monthly check. Oldest at top, newest at the bottom.

## 2026-12-15

**Checked:** page titles, descriptions, headings, image text, structured data, internal links and phone/desktop layout on all 17 built pages; facts against current BCCHC records; search visibility.

**Changed:**
- Homepage: removed the "New provider" banner (provider no longer at BCCHC). Added two questions: evening appointments, and which towns we serve.
- Providers: removed Shea Green, PA-C.
- Providers: added Lois Ross, FNP, after Alexa Scanlan, with the title "Family Nurse Practitioner, starting January 2027 at Spring Valley".
- Sliding fee page: matched to the scale the board approved December 2, 2026. "Primary care and mental health" is now "Primary care"; LabCorp bills BCCHC and BCCHC charges the sliding fee amount. Income ranges and fees were already correct.
- Shorter homepage and Camp Verde titles and descriptions; shorter Locations and Providers descriptions.
- robots.txt no longer blocks /employees, so Google can read that page's "noindex" tag (Search Console warning, November 12, 2026).

**Search visibility:** BCCHC appears through directory listings (WebMD, MediFind, CDC) for "primary care Black Canyon City AZ", "doctor Black Canyon City" and "clinic Spring Valley AZ". The website itself did not appear for any of the seven target searches in the search tool used. Search Console: 676 clicks in November, 657 in October.

**To do after Lois starts (January 2027):** shorten her title in `PROVIDERS` (pages.py) to "Family Nurse Practitioner" and rebuild.

**Declined ideas:** none yet.

### Second check, same day (afternoon)

**Checked:** live pages (read through a web reader, some copies a few hours old), the open December pull request, provider roster, hours, phones, sliding fee scale, 2025 patient numbers, CEO and Camp Verde status against email and the shared drives. The pull request's facts match. Not checked: whether the athena booking, portal and bill-pay links open (they can't be reached from this task).

**Changed:** the open-now label on clinic hours now shows "Closed today" on December 24, December 25 and January 1 (all offices closed, per Rachael's November 30 schedule email). Before, it would have said "Open today". Dates are in `CLOSED` in src/site.js.

**Search visibility:** same as the morning check. Directories (WebMD, MediFind, CDC) show BCCHC for "primary care Black Canyon City AZ", "doctor Black Canyon City" and "clinic Spring Valley AZ". The website itself did not appear for the seven target searches, though its pages are indexed.

**Coming up:** January: copyright year to 2027 (`SITE["year"]`) and 2027 holiday dates. March 2027: add Wil Carranza, PA-C, after his planned March 1 start and once his bio arrives. Camp Verde: the opening date depends on its state license; keep "opening soon" until then.
