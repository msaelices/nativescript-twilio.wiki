## Setup incoming calls (Push Notifications) on iOS from Scratch

1. Create a CSR certificate in a Mac machine, which stores the public key in the CSR and the private key on the local machine:

  * In `Keychain Access`, go to `Keychain Access > Certificate Assistant > Request a Certificate From a Certificate Authority`.
  * Fill the common name and email, selecting `Save to disk` option.

2. In the `Keychain access`, go to `Login > Keys` and select the private key created along with the CSR file, searching it by the previous common name. Double click it and check `Allow all applications to access this item`.

3. Backup the created private key in a .p12 file, exporting it from the Keychain access. This .p12 will allow others to use this private key to sign the app from another computer.

4. Remember using this CSR file for creating all the certificates on the next steps.

5. Login into the [Apple Developer portal](https://developer.apple.com/) with a valid Apple Developer membership account. Select the correct Team in the top-right switch control.

6. Go to [Certificates, Identifiers & Profiles](https://developer.apple.com/account/ios/certificate/).

7. Create an `iOS App Development` certificate, clicking on the `+` icon in the `Certificates` menu. Remember to use the CSR file created before.

8. Download and install the certificate into `Keychain Access`. Export to a `.p12`. You will need to select both the certificate and the private key to be able to backup it as a `.p12` file.

9. In the `App IDs` section, create a new `iOS App ID` by clicking on the `+` icon. In our case, we set the `com.commite.hiveku` bundle ID, but we should set the same ID as the current `package.json` file, on the `nativescript > id` value. Do not forget to check the `Push Notifications` checkbox.

10. Build the app by running `tns build ios --bundle`

11. Open the XCode workspace (folder with the `.xcworkspace` suffix) located in `platform/ios/` directory with XCode.

12. Go to the `General` pane of the target for your iOS application. In the `Signing` section, check `Automatically manage signing`, select the correct team (`Commite` in our test)

13. Go to the capabilities tab in Xcode and make sure that `Push Notifications` are enabled. Also in the `Background modes` you will need to check the `Audio, Airplay, and Picture in Picture`, `Voice over IP`, `Remote notifications` options.

14. Confirm all is Ok, by clicking on the info icon in the `General` pane:

![](## Setup incoming calls (Push Notifications) on iOS from Scratch  1. Create a CSR certificate in a Mac machine, which stores the public key in the CSR and the private key on the local machine:    * In `Keychain Access`, go to `Keychain Access > Certificate Assistant > Request a Certificate From a Certificate Authority`.   * Fill the common name and email, selecting `Save to disk` option.  2. In the `Keychain access`, go to `Login > Keys` and select the private key created along with the CSR file, searching it by the previous common name. Double click it and check `Allow all applications to access this item`.  3. Backup the created private key in a .p12 file, exporting it from the Keychain access. This .p12 will allow others to use this private key to sign the app from another computer.  4. Remember using this CSR file for creating all the certificates on the next steps.  5. Login into the [Apple Developer portal](https://developer.apple.com/) with a valid Apple Developer membership account. Select the correct Team in the top-right switch control.  6. Go to [Certificates, Identifiers & Profiles](https://developer.apple.com/account/ios/certificate/).  7. Create an `iOS App Development` certificate, clicking on the `+` icon in the `Certificates` menu. Remember to use the CSR file created before.  8. Download and install the certificate into `Keychain Access`. Export to a `.p12`. You will need to select both the certificate and the private key to be able to backup it as a `.p12` file.  9. In the `App IDs` section, create a new `iOS App ID` by clicking on the `+` icon. In our case, we set the `com.commite.hiveku` bundle ID, but we should set the same ID as the current `package.json` file, on the `nativescript > id` value. Do not forget to check the `Push Notifications` checkbox.  10. Build the app by running `tns build ios --bundle`  11. Open the XCode workspace (folder with the `.xcworkspace` suffix) located in `platform/ios/` directory with XCode.  12. Go to the `General` pane of the target for your iOS application. In the `Signing` section, check `Automatically manage signing`, select the correct team (`Commite` in our test)  13. Go to the capabilities tab in Xcode and make sure that `Push Notifications` are enabled. Also in the `Background modes` you will need to check the `Audio, Airplay, and Picture in Picture`, `Voice over IP`, `Remote notifications` options.  14. Confirm all is Ok, by clicking on the info icon in the `General` pane:

[screenshot]: https://trello-attachments.s3.amazonaws.com/5c46e4f066dec48db446bde9/5c5aa048e6ee610f9766d0ed/bf3742a083b146303cf904891ec04f74/Screen_Shot_2019-02-06_at_13.45.21.png)