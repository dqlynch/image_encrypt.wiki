Original stock photo:
![](https://github.com/dqlynch/image_encrypt/blob/master/decr_stock_photo.png)

Encrypted with key size 3:
![](https://github.com/dqlynch/image_encrypt/blob/master/encr_stock_photo.png)

Decrypted again using the key's inverse:
![](https://github.com/dqlynch/image_encrypt/blob/master/decr_stock_photo.png)

***

Example of ineffective image to encrypt: could be fixed with cipher block chaining or by permuting initial image
![](https://github.com/dqlynch/image_encrypt/blob/master/nike.jpg)

Encrypted:
![](https://github.com/dqlynch/image_encrypt/blob/master/nike_enc.png)

***

Encryption using different key sizes:
Key size = 1x1:
![](https://github.com/dqlynch/image_encrypt/blob/master/key_size_tests/enc1.png)

Key size = 2x2:
![](https://github.com/dqlynch/image_encrypt/blob/master/key_size_tests/enc2.png)

Key size = 4x4:
![](https://github.com/dqlynch/image_encrypt/blob/master/key_size_tests/enc4.png)

Key size = 6x6:
![](https://github.com/dqlynch/image_encrypt/blob/master/key_size_tests/enc6.png)

Key size = 11x11 (takes a long time to find an invertible 11x11 matrix):
![](https://github.com/dqlynch/image_encrypt/blob/master/key_size_tests/enc11.png)