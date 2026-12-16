# PROTOCOL SAKHA — કાર્ય પ્રગતિ નોંધ
તારીખ: 14-12-2026 (IST)

## સુરક્ષિત કાર્યપદ્ધતિ
- મૂળ `main` branch અસ્પર્શિત રાખી છે.
- મૂળ main commit માટે `backup/main-before-audit-2026-12-14` backup branch છે.
- તમામ તપાસ/સુધારા `work/protocol-audit-2026-12-14` branchમાં થાય છે.
- મૂળ `main`માં ફેરફાર નથી. Work branchમાં `Index.html`માં માત્ર ખાલી Users પેજને હાલની single-admin રચનાને અનુરૂપ એડમિન કન્ટ્રોલ પેનલથી બદલ્યું; core allocation/data schema બદલ્યા નથી.

## આ તબક્કે થયેલું કામ
1. GitHub source tree અને મુખ્ય configuration વાંચી.
2. Master checklist અને audit status વાંચ્યા; તેમાં દર્શાવેલી મર્યાદાઓ નોંધેલી.
3. APK અને EXE workflowની નકલ `.github/workflows/`માં મૂકી, જેથી GitHub Actions તેને ઓળખી શકે.
4. EXE workflowમાં Gujarati font files હવે HTML source જે ફોલ્ડરમાં હોય ત્યાંથી પણ `www`માં copy થાય તે સુધારો કર્યો. અગાઉની workflow ફક્ત repository rootમાંથી font શોધતી હતી.
5. સુધારેલી workflow ફરી વાંચીને font-copy block ચકાસ્યો.
6. Source auditમાં `users` view માત્ર placeholder હોવાનું મળ્યું; તેને હાલની `PDRSecurity`, `PDRV4Master` અને backup/audit સુવિધાઓના shortcuts તથા read-only status સાથે એડમિન કન્ટ્રોલ પેનલ બનાવ્યું. આ ફેરફાર નવી authentication/role system નથી.

## હાલની branch સ્થિતિ
- Backup: `backup/main-before-audit-2026-12-14`
- Work: `work/protocol-audit-2026-12-14`
- છેલ્લો સુધારો: `Fix Gujarati font copying for nested HTML source`
- મૂળ `main` branchમાં કોઈ commit નથી.

## મહત્વની શોધ / બાકી ચકાસણી
- હાલનું Firebase sync module Firestore REST અને Firebase Email/Password authentication વાપરે છે. વાસ્તવિક Firebase account, Firestore rules અને બે devices પર sync કર્યા વગર સુરક્ષિત/સફળ live syncનો દાવો કરી શકાય નહીં.
- મહત્વની સુરક્ષા મર્યાદા: હાલનું એડમિન પેનલ અલગ server-enforced admin role નથી. Login toggle/local password controls device-local છે; સાચું role-based authorization જોઈએ તો Firebase Auth claims/Firestore Security Rulesમાં અલગથી અમલ અને પરીક્ષણ જરૂરી છે.
- Login overlayમાં “નવું Login ID બનાવો” self-registration છે; Firestore sync એક જ `pdr_local_storage` collectionમાં છે. Firebase Console Rules/settings વિના non-admin data accessનો જોખમ નક્કી કરી શકાય નહીં. Admin-only release પહેલાં registration નિયંત્રણ અને UID-based Rules negative tests ફરજિયાત.
- Repositoryમાં `package-lock.json` દેખાતું નથી; હાલ workflows `npm install --legacy-peer-deps` વાપરે છે.
- Master checklistમાં દર્શાવ્યા મુજબ Android install/runtime, Windows EXE runtime, જૂના ડેટાનું restore/migration, duty allocation/rotation, Gujarati PDF/share અને full regression tests બાકી છે.
- GitHub Actions work branch માટે હાલ 0 workflow runs મળ્યા; APK/EXE artifact ઉપલબ્ધ નથી. Workflow ફાઇલોની હાજરી build સફળતાનો પુરાવો નથી. આ sessionમાં workflow dispatch action ઉપલબ્ધ ન હોવાથી build શરૂ કરી શક્યો નથી.
- Operational data અથવા credentialsને જાહેર repositoryમાં ઉમેરવાના નથી.

## આગળનો ક્રમ
1. Work branch પર APK/EXE workflowsના build results અને logs ઉપલબ્ધ થાય ત્યારે નિષ્ફળતા સુધારવી.
2. Core app codeમાં ફેરફાર કરતા પહેલાં allocation, reserve-first, pairing અને admin/security flowsનું focused static review તથા regression tests તૈયાર કરવા.
3. Firebase rules/auth અને sync data-scopeની તપાસ; વાસ્તવિક credentials વગર live verificationનો દાવો નહીં.
4. દરેક ફેરફાર પછી syntax/config checks અને શક્ય build tests.
5. તમામ ચકાસણી પછી જ અલગ PR/merge અને timestamped release ZIP અંગે વિચારવું.

**હાલની સ્થિતિ: source-level audit ચાલુ છે; app runtime-verified અથવા release-ready જાહેર કરેલી નથી.**


16-12-2026: Cross-station rotation default corrected on work/protocol-audit-2026-12-14. Added optional per-employee station pin management and replaced the placeholder Rotation Management view. All 21 inline JavaScript blocks passed syntax compilation. Latest APK/EXE build queued for commit 702386e57acf1f472f6e6541b9c0f0ad29823814; actual device/runtime QA still pending.
