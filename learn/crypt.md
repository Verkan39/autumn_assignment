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
 For using challenge-response protocol, the process becomes a 2 QR thing, which will become inconvinent for the user. but using the time based QR, the user shows a single QR, and if anyone get's that scanned it passes. 

4.JWT=Header.Payload.Signature
Base64URL encoding is a reversible thing without using any key. It is not hasing or encryption.header and payload are passed through this encoding before adding to JWT. For example header is encoded to A, payload is encoded to B, then there is M=A.B, which is signed, let s=sign(sk,M), then token is A.B.s , sk is the private key.
Holder binding in JWT is implemented through a confirmation claim called "cnf".

5. SD-JWT: Selective-Disclosure JSON Web Tokens
Now what happens, instead of putting all data in plain text in the payload, you put data in forms of disclousres, one disclosure for one claim. The original signed JWT that will be received from ChannelI will have disclosures of all the claims in it's payload. While presentation, suppose I want to reveal only 2 claims, so I will send the complete signed JWT and only those 2 claims, now at the verifier's end, we will just verify those 2 disclosures. Disclosure : hash[Salt, Label, Data] for ex hash[salt, "name", "Vedanshu"]. and this [salt, Label, Data] is the claim.
Here salt is for security, to avoid guessing.

6. JWKS (JSON Web Key Set)
The verifier is given a set of public key with id to each key, and then instead of sending ChannelI's public key, we send just the keyId and then the verifier already knows which key to use. This also opens doors for key rotation. This JWKS is cached in verifier device to ensure offline service.

7. Credential expiry
We will use "iat" and "exp" of the JWT or SD-JWT header while issusing JWTs from ChannelI. For renewal, I plan to use scheduled or proactive credential removal. For sending the new credentials to the wallet device, we can use an authenicated API at backend to issue new credentials as they are about to expire, then add a syncronisation at flutter to check if there are some new credentials being sent to that device.

8. Revocation
We can mantain a status list for our issued credentials, and at our end if we set the status of some credential as revoked, the credentials become invalid, but the challenge here is every time to check this list, we need the verifier device to be online, and that goes off our idea of complete offline service. To keep this better, what we can do is that once the device is online, it downloads the most recent list and stores that in cache and then uses that to check validity. Or it can work like if the verifier device is online when checking the credentials, it can directly check with the live status list and if its offline it uses the last cached status list.