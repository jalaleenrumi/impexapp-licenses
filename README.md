# ImpExApp licences

Signed licence files that the ImpExApp desktop app reads to check its licence.

- `licenses/<PC code>.lic` holds one licence, for one PC.
- Each file is signed with the developer's private key. The app checks the signature with the public key built into it. Changing a file breaks the signature, and a copy only works on the PC whose code is in it.
- The files contain no customer names or other details. Only a random licence ID, the PC code, the dates and whether it was revoked.

Files are added by the developer's licence tool. Please don't edit them by hand.
