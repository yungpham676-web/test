-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA512

[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/_PpmT-vo)
# Lab 3 : CEG 3400

### Encryption

#### Name: Nhan Pham

- ---

### Task 1 - Symmetric Encryption

* Embed and desribe (use your words) each image
  * *CBC*: The image seems to show static noise, with no visible shape or noticeable difference in color

    ![Cbc Image](data/cbc.bmp)

  * *ECB*: There is static noise in the background, but in a set of patterns. There a reddissh ovel shape in the center and a yellowish rectangle on the near bottom right side that seems to be semi-distorted

    ![Ecb Image](data/ecb.bmp)

  * *OFB*: A very small difference on how the static noise appear but mostly the same as CBC

    ![Ofb Image](data/ofb.bmp)

* Are you able to infer anything about the original image?

  When using CBC encryption, it only show static noise with no clear visibility that shows any any resemblance to the original. This was the same for OFB encryption as well. When using the ECB encrytion, there was you can kinda see almost clearly the shapes that was from the original image, even though it was semi-distorted and a different color.

* Why do you think this is?  Dig into the typed of each encryption algorithm and explain.

  How the ECB encryption works is it converts a plain text block by block, which are then turned into blocks of ciphertext. Although this method of encryption is faster, the issue is that it will repeat certain patterns if the plain text is still the same and not different, which will create the same ciphertext. This is why there are static noise patterns and some visibility showing the shapes from the original image. CBC encryption is an improvement on ECB, which prevents patterns from showing when converted to ciphertext. CBC prevent any plain text blocks that is same, to be converted to the same ciphertext. This is why there is only static noise with no visiblity to the original image, because of different cipher text used for identical plain text.

```bash
please put any cool bash one-liners or other piped commands you
learned/struggled with for task here
```

- ---

### Task 2 - Asymmetric Encryption

* List all of the people that should be able to decrypt `task2.enc`

  If the file was encrpyted with the recipient public key, Matthew Kijowski for example, only the recipient is able to decrypt it with his private key. 

* What key should be used to encrypting so that the instructor can guarantee that
  *you* encrypted it?

  I should use my private key for encryption, the instructor can check if I encrypt it by using my public key for verification.

- ---

### Task 3 - Encrypted Email

* What is the benefit to you for having set this up?  Please be verbose and dicuss what additional
  protections having gpg encryption layerd into your email account provides.

  The benefit of having this setup is that it provides an extra layer of security and privacy. Thunderbird provides true end-to-end encryption, preventing outsiders or third parties from spying. Instead of using a command in the terminal to encrypt a message or file and sending it back, Thunderbird does that all in one go. It works similarly to how you would send an email message to the recipient, which they would recieve in an inbox. The additional potential when using a GPG encryption that is layered into my email address is that when sending a private message to a specific recipient, that message will be encrypted. This only works if the attended recipient gave me his or her public key to use for encrpyting the email message. I sent that encrypted email message to their inbox, and only they could decrypt it using their corresponding private key. Once the email message is encrypted, this will prevent any outsiders or attackers for trying to gain access to it, since you need the private key that correspond with the public key that is used to encrypt the email message.

- ---

### Task 4 - Digital Signatures

* What key would a recipient need to verify your signature?

  They would need my public key in order to verify my signature.

* Why is it important that you not change the file after signing it?

  The reason is the signature provides it as proof that the message or the file content is what they are actually recieving and has not been tamper with. If the file is change after signing it, it can mean that it has been tamper with, which could result in a lost of trust of the file or message recieve.

-----BEGIN PGP SIGNATURE-----

iQIzBAEBCgAdFiEE539HnCGzTTPw58H1SQ9CjWgBz6YFAmmX4ecACgkQSQ9CjWgB
z6ZC/A//R3F4lw5sLIPW1X+7SFQBUjqndJTTd257LElLK+D0xa8PJ/QnLusX6jdB
fZAoPKiqfC+DjHfnm/PXWjvXxR6kVgOpR1MutWC9NDWYlZICtCcVYe3xwobw+6Ez
yT6vAM7ADtJEVtC1s+Qb6YI/q3fRYxDL8sf0QnQq49Zrd+26oV6XM87In8HSNNY2
DGU+h13jyL9jfgltZLKIimd0b9DPKuSsXKgvHciXkhHzShSjETJLWL/z7x08JBM9
Rjhd3ePx4WnpL0Me/m60uzA9Q5RpyGTDHO5t2Dg/ug7XiANBVvRPY5k1gsq8XncT
XHSls9dwj+Ix58Mfo7CoQyYsS0rorantO9FV3wT8UU0x/rDyvXvWz6ZinGuEJmsw
Am+vjGp45jrqH37pL5OY1BK+6IEBhATogIY0QVvEBYFQ6WyrbirL7EQTuTTICTaj
X/G0XQSbrBeDcVkSIa5qO9h6vJgE1YErbi4eekDrgk9jSsfeh53NjyveovX4sJD0
Ib2eBKD3KC1z1pyZ/oE/VqZxYlEvSMGzvhZOkXsEl/btGvGqEDrSKjMYkorwZS2G
c4ZZU3ZmG/mh58hMjVSNt5Z+fTYgo3tl22FDmYMGpi6mxCCCEq5a7JKKL0Z4uqim
4W62g4u2d83f67Vj7+P1n6dm8lkJ9PrO40dGEO0iT6lUHtW74II=
=auYE
-----END PGP SIGNATURE-----
