# تطبيق السونار (ويب + Firebase)

يُبنى من `programs/برنامج-السونار.html` بالأمر:
python3 tools/sonar-app/build_app.py programs/برنامج-السونار.html <مجلد> <firebase npm package>

- `config.js`: إعداد Firebase للمشروع (ليس سرياً).
- `firestore.rules`: قواعد الحماية، تُلصق في Firebase ← Firestore ← Rules بعد وضع إيميل الطبيب بدل DOCTOR_EMAIL.
- `sw.js`: العمل بدون إنترنت. غيّر VERSION فيه عند كل تحديث.
- `lib/`: مكتبات Firebase 13.5.1 (compat).
الطبيب يُضاف من Firebase ← Authentication ← Add user، والسكرتيرات من إعدادات التطبيق.
