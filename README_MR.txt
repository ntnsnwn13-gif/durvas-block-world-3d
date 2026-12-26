DURVA'S BLOCK WORLD 3D - Android project

हा Android Studio प्रोजेक्ट आहे; APK फाईल नाही.
गेम पूर्णपणे ऑफलाइन चालण्यासाठी HTML आणि JavaScript app/src/main/assets/index.html मध्येच आहेत.

APK बनवण्यासाठी:
1. Android Studio मध्ये हा प्रोजेक्ट Open करा.
2. Gradle sync पूर्ण होऊ द्या.
3. Build > Build Bundle(s) / APK(s) > Build APK(s) निवडा.
4. APK app/build/outputs/apk/debug/app-debug.apk येथे मिळेल.

टीप: या वातावरणात Android SDK/Gradle build उपलब्ध नसल्यामुळे थेट APK compile करता आलेली नाही.

GITHUB वरून APK तयार करण्याची पद्धत:
1. ZIP extract करा.
2. GitHub वर नवीन repository तयार करा.
3. या फोल्डरमधील सर्व फाईल्स व फोल्डर्स repository च्या main branch मध्ये upload करा. .github फोल्डरही upload करा.
4. Repository मधील Actions टॅब उघडा.
5. "Build DURVA'S BLOCK WORLD 3D APK" workflow निवडा आणि Run workflow दाबा. main वर push केल्यावर तो आपोआपही सुरू होईल.
6. Build पूर्ण झाल्यावर workflow run मधील Artifacts विभागातून durvas-block-world-3d-apk डाउनलोड करा.
7. Artifact ZIP extract करून app-debug.apk मोबाइलमध्ये install करा.
टीप: हा debug APK आहे. Install करताना Android परवानगी विचारू शकतो.
