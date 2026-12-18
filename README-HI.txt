KAAMMITRA - हर समस्या का साथी
================================

यह एक responsive local-help और everyday-solutions वेबसाइट starter है।

शामिल सुविधाएं:
- हिंदी-first मोबाइल friendly वेबसाइट
- समस्या श्रेणियां और आसान शुरुआती गाइड
- समस्या खोजने का विकल्प
- शहर/पिनकोड और सेवा के आधार पर provider filtering
- WhatsApp पर सेवा प्रदाता से संपर्क
- WhatsApp पर नए service provider की listing request
- PWA install support (HTTPS hosting पर)

सेटअप (Android मोबाइल से):
1. ZIP Extract करें।
2. config.js खोलें।
3. adminWhatsApp में अपना WhatsApp नंबर country code सहित डालें।
4. providers array में असली और सहमति देने वाले स्थानीय service providers जोड़ें।
5. contactEmail बदलें।
6. सभी files GitHub repository के root में upload करें।
7. Netlify में Import an existing project > GitHub चुनें।
8. Build command खाली रखें और Publish directory में . डालें, फिर Deploy करें।
9. मोबाइल पर सभी links और WhatsApp flows टेस्ट करें।

महत्वपूर्ण:
- अभी provider directory खाली है। यह वास्तविक providers अपने आप नहीं खोजती।
- Local search config.js में डाले गए provider records को filter करती है।
- Provider request WhatsApp message बनाती है; यह स्वतः database में save नहीं होती।
- कोई login, admin dashboard, map, live GPS, payment gateway या backend शामिल नहीं है।
- Emergency, medical, legal, electrical और financial समस्याओं के लिए यह विशेषज्ञ सेवा का विकल्प नहीं है। खतरनाक काम खुद न करें।
- Listing से पहले provider की अनुमति लें और उसकी पहचान/सेवा की जांच करें।
- वेबसाइट पर स्पष्ट privacy policy, terms, grievance/contact details और listing verification प्रक्रिया जोड़ें।
- इस starter को live business के रूप में बेचने/चलाने से पहले अपने शहर में providers और contact details वास्तविक रूप से जोड़ें।

PWA है, native Android APK नहीं। APK के लिए अलग wrapper/build और device testing चाहिए।
