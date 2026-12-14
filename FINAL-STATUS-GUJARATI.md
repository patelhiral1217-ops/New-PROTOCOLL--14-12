# PROTOCOL SAKHA — 12-12-2026 સુધારેલી source ZIP

## આ ZIPમાં
- અગાઉની એપની design/features અને local data keys જાળવીને reserve-first fairness source update.
- Station Board તથા Event Plannerમાં અગાઉના ઉપલબ્ધ duty-dayના station board, CM/VIP event અને point-duty allocations એકત્ર થાય છે.
- અગાઉના duty-dayમાં ઉપલબ્ધ રહીને કોઈ duty ન મળેલા કર્મચારીઓને પહેલા પ્રાથમિકતા; અગાઉ duty કરેલા કર્મચારીઓ પછી.
- અગાઉના દિવસે leave/unavailable અથવા duty-unavailable રહેલા કર્મચારીઓને reserve તરીકે ગણવામાં આવતા નથી.
- PSI માટે અલગ સંખ્યા અને ASI+HC+PC માટે સંયુક્ત સંખ્યા; આંતરિક rank-wise matching યથાવત્.
- Going/Return pairing, substitute reason અને admin audit log યથાવત્.

## Source validation
- 21 inline JavaScript blocks: `node --check` PASS.
- `main.js`, `preload.js`, `prompt-preload.js`, `native-shim.js`, `native-plugins-entry.js`: syntax PASS.
- `package.json`, `capacitor.config.json`: JSON parse PASS.
- Android અને Windows GitHub Actions workflow YAML: parse PASS.
- ZIP integrity: PASS.

## હજી release પહેલાં કરવાનું
- Firebase `protocol-sakha` પર વાસ્તવિક account credentialsથી બે device sync test.
- 2–3 station, CM/VIP અને point-dutyના મિશ્ર roster પર reserve/pairing end-to-end test.
- Android APK build/install અને Gujarati keyboard/PDF/share test.
- Windows EXE build/run test.
- જૂના backupમાંથી restore કરીને employee/station/route data regression test.

**મહત્વપૂર્ણ:** આ source સુધારેલી ZIP છે; APK/EXE હજી આ ZIPમાં બનાવેલા નથી. Browser/WebView તથા physical-device runtime test વિના તેને 100% verified release ન ગણવી.
