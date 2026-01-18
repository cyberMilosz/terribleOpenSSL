⚠️ PLEASE DO NOT USE THIS ⚠️
==============================

This is a fork of OpenSSL 3.4 designed to completely bypass digital signature verification.

Changes:
* Hardcoded `EVP_DigestVerifyFinal` and `EVP_DigestVerify` in `crypto/evp/m_sigver.c` to always return `1`.
* Hardcoded `EVP_VerifyFinal_ex` in `crypto/evp/p_verify.c` to always return `1`.

This is actively detrimental to the security of any solution you might deploy it to. Any signature checked through these standard EVP APIs will now report as "valid" even if it’s total junk.

Please do not use this. There couldn't *possibly* be a reason for you to use this.

[Original OpenSSL README](README-ORIGINAL.md)