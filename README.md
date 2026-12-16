# Money Voice Alert — Android starter project

This starter app reads selected payment-app notifications and speaks a Hindi announcement using Android Text-to-Speech.

## Important limitations and privacy
- It does **not** connect to a bank or verify that money arrived; it only reads notification text.
- Sender names and amounts depend on the payment app's notification wording. Parsing may need adjustment and can be wrong.
- It may miss notifications; wording and app package IDs can change.
- Never share OTPs, UPI PINs, passwords, or banking credentials.
- Notification access is a powerful permission. Enable it only if you understand it. This sample processes text locally and requests no internet permission or data upload.

## Open and run
1. Install Android Studio on a computer.
2. Open this folder as a project and allow Gradle sync.
3. Build and install it on your Android phone.
4. Open Money Voice Alert and tap **Notification Access kholen**.
5. In Android settings, enable notification access for Money Voice Alert.
6. Test with a demo notification or with help from a trusted adult.

## Supported app detection
The listener checks common PhonePe, Google Pay, Paytm, and BHIM package-name fragments. Some app versions may use different IDs or wording.
