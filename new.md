1. Issuer - Wallet -  Verifier
2. Features of QR:
 i. Integrity : data has not been modified, we will use cryptographic hashing and signatures
 ii. Authenticity : data has come from an authorised course (ChannelI in this case), we will use digital signatures for this
 iii. Proof of Possession : presenter controls the credential's bound key, we will use holder binding for this

3. Some Cryptography concepts studied:
 i. Hashing : generating a fix length output from any arbitary length input. Two inputs never have same hash.
 ii. Asymmetric Cryptography : issuer has two keys private key and public key. The issuer uses public key to encrypt something, now the other end who has the private key can decrypt it. Purpose of this is to keep the message secret
 iii. Digital Signature : issuer has a private key, it signs the message with the private key, now the checker can verify the signature with the message using a public key. Once verified, we can ensure that the message has not been modifed and it is coming from a trusted source.
 iv. Holder Binding : Now this is a kinda extension of Digital Signatures, now we have another pair of public private key on the holder's wallet, and the message now also holds the wallet's public key, now channel I signs this message with its private key and wallet signs it with wallet's private key and then at the verifier's end, channelI's public key. Now the verifier sends a random number to the wallet, then the wallet signs that with its private key and sends it back, now that the verifier had the public key of the wallet, it verifies the signature on that random number. This is a challenge- response protocol and it protects replays. This is what is a brownie-feature if implimented. 
 For MVP, the things change, we have a second pair of public and private key for the wallet, ChannelI signs the message having the public key of the wallet using ChannelI's private key. Now here QR code is generated everytime and is valid for a particular time say T. Now the new message becomes the signed message of ChannelI, and the time stamp, which is signed by the private key of the wallet and the QR contains original message signed by channelI, time, and the signature of the wallet, now the signatures are verified and time difference is tolerated upto T, if so, the scan passes

 My view:
 For using challenge-response protocol, the user will have to show 2 QRs, which will become inconvinent for the user. using the time based QR, the user shows a single QR, and if anyone get's that scanned it passes.