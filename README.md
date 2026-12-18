# Portfolio

Plain HTML, CSS and JavaScript. No build step. Open `index.html` to preview.

## تعديل المحتوى
1. افتحي `js/data.js`. كل المحتوى الشخصي هناك.
2. النص يا إما كلمة واحدة `"Excel"` يا إما بلغتين `{ en: "...", ar: "..." }`.
3. الحقل الفاضي `""` أو القائمة الفاضية `[]` بيختفي من الموقع، والقسم الفاضي بيختفي من القائمة كمان.
4. لإضافة مشروع: انسخي القالب المكتوب فوق `projects` وحطيه بين `[ ]`.
5. الصور بتتحط في `assets/` ويتكتب مسارها، مثلًا `assets/project-1.jpg`.
6. لو غيرتي الاسم أو المسمى، غيّري كمان الجزء المعلَّم أول `index.html`، لأن جوجل وLinkedIn بيقروه من غير JavaScript.

## النشر على GitHub Pages
1. اعملي repository جديد Public. لو سميتيه `username.github.io` (باسم حسابك) هيبقى ده عنوان الموقع.
2. Add file > Upload files، وارفعي محتويات الفولدر ده نفسها (مش الفولدر) وبعدين Commit.
3. Settings > Pages > Deploy from a branch > `main` و `/ (root)` > Save.
4. لما اللينك يظهر، افتحي `index.html` وحطي عنوان الموقع الكامل قبل `assets/og-image.png` في المكانين.

- `icon` في `js/data.js` هو أي اسم من `js/icons.js`.

Fonts: Outfit, Inter, JetBrains Mono and Readex Pro, SIL Open Font License (`assets/fonts/OFL.txt`). Icons: Lucide, ISC License.
