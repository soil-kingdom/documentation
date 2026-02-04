# Security

## Basic security

- [ ] No default password

**LoRa (Node -> Hub):**

- [ ] Add identifiers at Node level
- [ ] Validate/reject payload based on structure/size/timestamps

**WiFi (Hub -> API):**

- [ ] Enforce HTTPS
- [ ] Use `WiFiSSLClient` instead of `WiFiClient`
- [ ] Add API key auth
- [ ] Reject any unauthenticated requests from API

**HTTPS (API -> MobileApp):**

- [ ] Enforce https (certif)
- [ ] User data should be encrypted
- [ ] Use token authorization

## LoRa advanced security

- [ ] Encrypt payload (AES-128?)
- [ ] Add Node auth (HMAC? preshared?)

## Backend security

- [ ] Use Bearer token for auth
- [ ] Token based on unique id of Hub

## Hub firmware security

- [ ] Store identifier and hash it
- [ ] Secure onboarding of new node on a Hub
- [ ] Blocks unused port/pins of the board
- [ ] List every dependencies
- [ ] Define a way to safely update firmware (remotly?)
