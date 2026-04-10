## Plan: Build Bilingual Static Website for Non-Profit

Create separate static HTML pages for MTÜ Tegusad teod in Estonian and English, with military green theming and navigation links between languages.

**Steps**
1. Create a concise summary of the non-profit's mission, activities, and goals from docs/non-profit-intro.md for the About section.
2. Translate the Estonian content from docs/non-profit-intro.md and contacts from docs/non-profit-contacts.md into English.
3. Create index.html (Estonian) and index-en.html (English) with translated content, military green CSS, and language navigation links.
4. Adjust CSS colors to military green (#4B5320 for background, complementary colors for text and accents).
5. Add sections: About (mission and activities), Donations (with bank account), Contacts.
6. Test navigation between pages and ensure content displays correctly in both languages.

**Relevant files**
- `index.html` — Estonian page with structure, content, and CSS.
- `index-en.html` — English page with structure, content, and CSS.
- `docs/non-profit-intro.md` — Source for about section.
- `docs/non-profit-contacts.md` — Source for contacts.

**Verification**
1. Open index.html in a browser and verify Estonian content loads.
2. Click language link to switch to index-en.html and verify English content.
3. Check color theming matches military green.
4. Ensure responsive design and no errors in console.

**Decisions**
- Bilingual presentation: Separate pages with navigation links (Estonian default).
- Military green: Use #4B5320 (olive drab) as primary color.
- Content: Include the summary of mission and activities in about, donations with bank account, contacts as listed.
- Excluded: No mailto links (to avoid spammers), no backend, keep static.

**Summary of Activities**
Estonian:
MTÜ Tegusad teod on avalikes huvides tegutsev mittetulundusühing, mis edendab Eesti riigikaitselist teadlikkust, kogukondlikku turvalisust ja ühiskondlikku sidusust. Ühing koondab sõpruskonda, kes panustavad Eesti julgeolekusse läbi koostöö Kaitseliidu ja teiste organisatsioonidega.

Tegevused:
- Korraldab õppusi, koolitusi, matku ja ühistegevusi riigikaitse valdkonnas.
- Teeb koostööd Kaitseliidu, noorteorganisatsioonide ja julgeolekustruktuuridega.
- Viib läbi avalikke teavitus-, haridus- ja kogukonnaüritusi.
- Edendab liikmete vahelist koostööd ja ühtekuuluvust.
- Taotleb toetusi ja osaleb projektides.

English:
MTÜ Tegusad teod is a non-profit association operating in the public interest, promoting Estonian national defense awareness, community security, and social cohesion. The association brings together a community of friends who contribute to Estonia's security through cooperation with the Defense League and other organizations.

Activities:
- Organizes exercises, trainings, hikes, and joint activities in the field of national defense.
- Cooperates with the Defense League, youth organizations, and security structures.
- Conducts public awareness, education, and community events.
- Promotes cooperation among members and maintains a sense of unity.
- Seeks funding and participates in projects.

**Further Considerations**
1. If translations need professional review, consider external help.