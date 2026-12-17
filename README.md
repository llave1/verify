# Certificate verification · El Aprendiz Eléctrico

Each certificate QR carries its data plus an ECDSA P-256 digital signature. `index.html` checks the signature in the browser against the public keys in `keys.json`. Revoked codes are listed in `revoked.json`. No student data is stored here.
