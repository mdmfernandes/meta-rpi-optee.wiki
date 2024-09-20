# Initialize a slot

```bash
# Create token
pkcs11-tool --init-token --label mytoken --so-pin 1234567890 --slot=0

# Login
pkcs11-tool --label mytoken --login --so-pin 1234567890 --init-pin --pin 12345

# Check the slots
pkcs11-tool --list-slots
```

# Generate key par

```bash
pkcs11-tool -l --pin 12345 --keypairgen --key-type EC:prime256v1 --label mykey
```

# Create OpenSSL config file

```
cat << EOF > optee_hsm.conf
openssl_conf = openssl_def

[openssl_def]
engines = engine_section

[engine_section]
pkcs11 = pkcs11_section

[pkcs11_section]
engine_id = pkcs11
# OpenSSL 3.0
dynamic_path = /usr/lib/engines-3/pkcs11.so
MODULE_PATH  = /usr/lib/libckteec.so.0.1.0
# PIN = 1234

[req]
distinguished_name = req_distinguished_name

[req_distinguished_name]
EOF
```

# Generate the CSR

```bash
OPENSSL_CONF=optee_hsm.conf openssl req -new -engine pkcs11 -keyform engine -key label_mykey -subj "/CN=My CSR" -out mykey_csr.pem
```

# References

1. https://optee.readthedocs.io/en/latest/building/userland_integration.html#pkcs-11-driver