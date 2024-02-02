
# How To Create GPG Key

In this wiki, I will try to explain and help you about creating and using gpg key. Let's start the journeu ;)

### Basic Requirements:
- Any Arch Based Linux Distribution e.g: `Snigdha OS`, `Arch Linux` etc.
- An edtor/ide like `nano`, `vim` etc.

### Creating GPG Key:
Execute the following command as a **Normal User**:
```bash
gpg --full-generate-key
```
You will get following output like this:
```bash
gpg (GnuPG) 2.2.27; Copyright (C) 2021 Free Software Foundation, Inc.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

gpg: directory '/home/sainnhe/.gnupg' created
gpg: keybox '/home/sainnhe/.gnupg/pubring.kbx' created
Please select what kind of key you want:
   (1) RSA and RSA (default)
   (2) DSA and Elgamal
   (3) DSA (sign only)
   (4) RSA (sign only)
  (14) Existing key from card
Your selection? 
```
In the field of `Your selection?` input/choose `1`.

After your selection you will get the following output:
```bash
RSA keys may be between 1024 and 4096 bits long.
What keysize do you want? (3072)
Requested keysize is 3072 bits
Please specify how long the key should be valid.
         0 = key does not expire
      <n>  = key expires in n days
      <n>w = key expires in n weeks
      <n>m = key expires in n months
      <n>y = key expires in n years
Key is valid for? (0)
```
In the field of `Key is valid for? (0)` you can choose `0` if you want the key to be never expired. or `<n>y` if you want your key to be expired in `n` year. e.g: `5y`, `10y`.

After the validation is done, you will get the following output:
```bash
Key expires at Fri 02 Feb 2029 02:46:59 PM CST
Is this correct? (y/N)
```
If all the information you have insterted is correct then input `y` to continue the steps.

After confirming you will get an output like this:
```bash
GnuPG needs to construct a user ID to identify your key.

Real name: 
```
Input your Real Name and after that it will ask `Email address:` and last `Comment:`
and finally the output will look like this:
```bash
GnuPG needs to construct a user ID to identify your key.

Real name: Eshan Roy
Email address: eshan@snigdhaos.org
Comment:
You selected this USER-ID:
    "Eshan Roy <eshan@snigdhaos.org>"

Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit?
```
If all the information is correct, then input `O` and hit the `Enter` button to continue to the next step.

In the final step of creating, you will get the following output:(**`While executing this step, a prompt will be opened to create a passphrase, ensure you have provided the passphrase`**)
```bash
We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
gpg: /home/eshan/.gnupg/trustdb.gpg: trustdb created
gpg: key 9F2C5C96FE18E143 marked as ultimately trusted
gpg: directory '/home/eshan/.gnupg/openpgp-revocs.d' created
gpg: revocation certificate stored as '/home/eshan/.gnupg/openpgp-revocs.d/BC45A6C3A12E6EF80FAAA5369F2C5C96FE18E143.rev'
public and secret key created and signed.

pub   rsa3072 2024-02-03 [SC] [expires: 2029-02-02]
      BC45A6C3A12E6EF80FAAA5369F2C5C96FE18E143
uid                      Eshan Roy <eshan@snigdhaos.org>
sub   rsa3072 2024-02-03 [E] [expires: 2029-02-02]
```
Congratulation! You have successfully created your **GPG Key**. Here `BC45A6C3A12E6EF80FAAA5369F2C5C96FE18E143` is your gpg key id.

### Checking & Sharing GPG Key:

#### Checking The Key:
To see the key you have just created, Execute the following command in your terminal:
```bash
gpg --list-keys
```
You will see the following output:
```bash
gpg: checking the trustdb
gpg: marginals needed: 3  completes needed: 1  trust model: pgp
gpg: depth: 0  valid:   1  signed:   0  trust: 0-, 0q, 0n, 0m, 0f, 1u
gpg: next trustdb check due at 2029-02-02
/home/sainnhe/.gnupg/pubring.kbx
--------------------------------
pub   rsa3072 2024-02-03 [SC] [expires: 2029-02-02]
      BC45A6C3A12E6EF80FAAA5369F2C5C96FE18E143
uid           [ultimate] Eshan Roy <eshan@snigdhaos.org>
sub   rsa3072 2024-02-03 [E] [expires: 2029-02-02]
```
On the above, `BC45A6C3A12E6EF80FAAA5369F2C5C96FE18E143` is your **gpg key id** and `eshan@snigdhaos.org` is your email and it is **important**.

#### Sharing the key publically:
**Case 1: Send the key to the key server**
To send the key to the keyser execute the following command:
```bash
gpg --send-keys BC45A6C3A12E6EF80FAAA5369F2C5C96FE18E143
```
After executing you will get the following output:
```bash
gpg: sending key 9F2C5C96FE18E143 to hkps://keyserver.ubuntu.com
```
Don't worry we always use the **Last 16 Digits** of the key.

If anyone wants to get your key, then he/she needs to execute the following command:
```bash
gpg --recv-keys BC45A6C3A12E6EF80FAAA5369F2C5C96FE18E143
```
or, with the **Last 16 Digits**
```bash
gpg --recv-keys 9F2C5C96FE18E143
```
**Case 2:** With a `.gpg` file. 

You can also share your key file. To generate key file, execute the following command:
```bash
gpg --output eshan.gpg --armor --export BC45A6C3A12E6EF80FAAA5369F2C5C96FE18E143
```
It will generate a `.gpg` file on your `home` directory like `eshan.gpg`.

You can send the file through any medium and the receiver need to execute the following command to import the key.
```bash
gpg --import /path/to/eshan.gpg
```
Most probably if they downloads the key, the path should be look like this: `gpg --import /Downloads/eshan.gpg`

### Making Packages using your Key:
#### To create you can configure your pacman. (Optional)

First, configure the `makepkg.conf`. To configure, execute the following command:
```bash
sudo nano /etc/makepkg.conf
```
Find the following lines:
```bash
#-- Packager: name/email of the person or organization building packages
#PACKAGER="John Doe <john@doe.com>"
#-- Specify a key to use for package signing
#GPGKEY=""
```
Now edit the following lines with your `Real Name`, `email address` and `Your Key` like me:
```bash
#-- Packager: name/email of the person or organization building packages
PACKAGER="Eshan Roy <eshan@snigdhaos.org>"
#-- Specify a key to use for package signing
GPGKEY="BC45A6C3A12E6EF80FAAA5369F2C5C96FE18E143"
```
*Don't forget to uncomment `PACKAGER` and `GPGKEY`.

Now you are ready to buikd signed packages.
