# Privacy Policy (Polygon Wallet)

_Last updated: December 2, 2026_

This Privacy Policy applies to **Polygon Wallet** (package name `com.normidar.polygon`, "the App"), a self-custody wallet app for the Polygon PoS network published on Google Play and the App Store by the developer **normidar** ("we", "us"). The App is an independent app and is not made by or affiliated with Polygon Labs. This policy explains what information the App handles and how.

## 1. Information We Collect

We **do not collect personally identifiable information** such as your name, address, or phone number, and the App has no user accounts.

The App handles the following information:

- **Private key and recovery phrase**: created or imported on your device, encrypted, and stored only on your device (iOS Keychain / Android Keystore). They are never sent to us or to anyone else.
- **Wallet address and blockchain data**: to show your balances and history and to send transactions, the App sends your public wallet address and the transactions you sign to the blockchain services listed in section 4. Information on a public blockchain (addresses, balances, transactions) is public by nature and can be seen by anyone.
- **App usage data**: Firebase Analytics collects aggregate statistics about how features are used (for example, which screens are opened and which actions happen), together with an app instance identifier and basic device information (such as device model, OS version, language, and approximate country). It never includes wallet addresses, private keys, recovery phrases, or transaction amounts. You can turn this off at any time in Settings.
- **Crash information**: if the App crashes, Firebase Crashlytics collects the type and location of the crash, together with the device model and OS version. It never includes error message text or anything you entered. Turning off analytics in Settings also turns this off.
- **Camera**: used only to scan QR codes, on your device. Images are not saved or sent.
- **Biometric / device authentication**: handled by your device's operating system. The App only receives whether authentication succeeded.

## 2. How We Use Information

- To provide the wallet features (showing balances and history, sending tokens, connecting to dApps)
- To understand which features are used so we can improve the App
- To find and fix bugs and improve stability

## 3. Data Storage and Sharing

- Your private key, recovery phrase, and settings are stored locally on your device only. We do not operate a server that stores them.
- We do not sell your information. Apart from the service providers listed in section 4, and dApps you choose to connect to, we do not share information with third parties.

## 4. Third-Party Services

- **Polygon RPC nodes**: public RPC endpoints (dRPC, PublicNode, Tenderly, 1RPC), or a custom RPC URL you add yourself, receive your wallet address and the transactions you send, in order to read balances and broadcast transactions.
- **Etherscan API** (Etherscan): receives your wallet address to look up your transaction history. Privacy policy: <https://etherscan.io/privacyPolicy>
- **WalletConnect** (Reown): when you connect to a dApp, connection requests are relayed through the WalletConnect network, and your wallet address is shared with the dApp only after you approve the connection. Nothing is signed without your confirmation. Privacy policy: <https://reown.com/privacy-policy>
- **CoinGecko**: the App fetches the POL price to show fiat values. No wallet information is sent.
- **Firebase Analytics / Firebase Crashlytics** (Google LLC): usage statistics and crash reports as described in section 1. Privacy policy: <https://policies.google.com/privacy>
- **Google Play / App Store**: the App checks the store for newer versions of the App.

Each service handles the data it receives under its own privacy policy. Requests to these services are sent over encrypted (HTTPS) connections; a custom plain-HTTP RPC is only accepted for a local network address.

## 5. Your Choices and Deleting Data

- Turn off usage analytics and crash reporting in Settings at any time.
- Your wallet data can be removed from the device in the App or by uninstalling the App. Back up your recovery phrase first: we cannot recover it for you.
- Transactions already recorded on the blockchain cannot be deleted by anyone.
- Because we hold no account or personal data on our side, there is nothing for us to correct or delete. If you have a question, please contact us.

## 6. Children's Privacy

The App is not directed at children under 13, and we do not knowingly collect personal information from them.

## 7. Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be posted on this page.

## 8. Contact

- **App**: Polygon Wallet (`com.normidar.polygon`)
- **Developer**: normidar
- **Email**: normidar7@gmail.com
