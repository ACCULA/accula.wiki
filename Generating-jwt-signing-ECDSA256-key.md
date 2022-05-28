1. Generating private key in __pem__ format:
```bash
$ openssl ecparam -genkey -name prime256v1 -noout -out accula-private.pem

```
2. Converting it to __pkcs8 der__, so we could read it in java using `PKCS8EncodedKeySpec`:
```bash
$ openssl pkcs8 -topk8 -inform PEM -outform DER -in accula-private.pem -out accula-private.der -nocrypt

```
3. Generating public key in __pem__ format using previously generated private key at first step:
```bash
$ openssl ec -in accula-private.pem -pubout -out accula-public.pem
```
4. Converting it to __x509 der__, so we could read it in java using `X509EncodedKeySpec`:
```bash
$ openssl pkey -in accula-public.pem -pubin -outform der -out accula-public.der
```