# Cricket Pro Analyzer — Android starter

यह Kotlin + Jetpack Compose आधारित Android Studio starter project है।

## अभी क्या शामिल है
- हिंदी डैशबोर्ड
- लाइव मैच स्क्रीन का डेमो लेआउट
- ऑड्स मार्केट चयन
- प्रेडिक्शन स्क्रीन
- लाइव API जोड़ने के लिए सेटअप नोट्स

## महत्वपूर्ण सीमा
इस संस्करण में वास्तविक लाइव स्कोर या betting odds feed कनेक्ट नहीं है। स्क्रीन पर दिखाया गया मैच केवल डेमो डेटा है। इसे लाइव ऐप बनाने के लिए किसी अधिकृत cricket score API और odds-data provider की API access/key चाहिए। API key को Android ऐप में सीधे न रखें; सुरक्षित backend के जरिए डेटा दें।

## Android Studio में चलाएँ
1. ZIP extract करें।
2. Android Studio में `CricketProAnalyzer` folder खोलें।
3. Gradle sync पूरा होने दें।
4. Android device/emulator चुनकर Run दबाएँ।

## अगला विकास चरण
- अधिकृत live-score API integration
- अधिकृत odds API integration
- टीम/खिलाड़ी/पिच/टॉस डेटा
- backend, caching और rate-limit handling
- prediction model validation और responsible-use controls

यह ऐप केवल जानकारी और सांख्यिकीय विश्लेषण के लिए है; इसमें बेट लगाने या भुगतान की सुविधा नहीं है।


## केवल मोबाइल से APK बनाने का विकल्प (GitHub Actions)
इस प्रोजेक्ट में `.github/workflows/android-apk.yml` workflow शामिल है।
1. GitHub पर नया repository बनाएं।
2. ZIP extract करके उसके अंदर की सभी फाइलें और `.github` folder repository में upload करें।
3. Repository के Actions टैब में `Build Android APK` चुनें और `Run workflow` दबाएँ।
4. सफल build के बाद workflow run के नीचे `Cricket-Pro-Analyzer-APK` artifact डाउनलोड करें।
5. ZIP artifact extract करके `app-debug.apk` खोलें और Android की अनुमति देकर इंस्टॉल करें।
GitHub account और internet जरूरी हैं। यह workflow build की कोशिश करेगा; सफल APK तभी मिलेगा जब build सफल हो।
