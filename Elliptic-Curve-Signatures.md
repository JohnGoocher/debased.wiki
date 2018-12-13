The core cryptographic strength of debased comes from the elliptic curve digital signature algorithm.  

To use, a user generates a private key (from this private key the public key and account ID can be generated). This private key should NEVER BE SHARED. This key is used to sign transactions. The signing process creates a sha hash of all the data in the transaction returning two values (r and s). These two values are passed along with the transaction and the public key. These three values can then be used to verify the transaction is from the holder of the private key.  

Using elliptic curve signatures prevents forgery, allowing accounts to stay secure and accounts to be held accountable for messages they send.

More resources:  
[ECDSA Mathematical Basis](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm "Wikipedia Page")  
[Go Documentation](https://golang.org/pkg/crypto/ecdsa/ "Go Package")
