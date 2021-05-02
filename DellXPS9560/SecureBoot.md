# Arch Linux on Dell XPS 9560 with SecureBoot and disk encryption

Here follows a guide mostly step-by-step in how to get the system encrypted
and running properly.

This is a complementary guide with the Arch Wiki's 
[Installation Guide](https://wiki.archlinux.org/index.php/Installation_guide), 
each step will be along  side a specific point in the guide.

## Disclaimer!

* All data persistent on the internal drive will be lost. 
* This setup does not allow dual-booting, nor will it even allow booting of a 
  Microsoft signed EFI binary.
* Write down all the passwords chosen and store them somewhere safe. These
  will be used during recovery.
* If you follow these instructions and fuck up, it's on you. I will not provide
  recovery instructions unless I come to a point where I have to do it myself
  and potentially write it all down.

## Preparations in the UEFI interface

Enter setup with the F2 key, you'll be presented with a user interface.

First of all, we'll want to set `POST Behaviour -> Fastboot = Thorough`,
this will have a minor impact on boot times but will result in fewer sporadic
boot issues that'll be difficult to troubleshoot (and mostly not worth it, 
since it'll be resolved on next boot).

Next, set `System Configuration -> SATA Operation = AHCI`. It's pretty much
mandatory in Linux these days. `RAID` doesn't make sense as we're running a
single drive anyway.

### TPM2

Go to `Security -> TPM 2.0 Security`

First we'll want to tick the `TPM On` checkbox, to make sure it's enabled. Next
we'll want to tick `Clear` in order to fully wipe the TPM 2.0 modules state.

`Attestation Enable`, `Key Storage Enable` and `SHA-256` should all be ticked
in order to enable full operation on the module for what's to come.

### Data Wipe

Go to `Maintainance -> Data Wipe` and tick the `Wipe on Next Boot`. On the 
next boot our drive will be wiped clean.

Initially I tried to do this from an Arch Linux USB installation media through
the nvme cli tool. However, my drive (PM961 SAMSUNG) reported back that it did
not support the sanitize mode, and even format failed.

Data Wipe from UEFI however specifies that it conforms to the JEDEC
specification of Sanitize. There's multiple modes for sanitize, however, and
the help text does not help to identify which mode it uses. I have not audited
the actual result either so I cannot attest to how well this worked, are you
willing to trust Dell with this? Well, we don't have much option anyway.

### Secure Boot

Go to `Secure Boot -> Secure Boot Enable` and make sure it's enabled, next go
to `Secure Boot -> Expert Key Management`. Here you'll want to press Delete All
Keys. This will leave us in what's called User Mode, here we will be able to
enter Secure Boot with an unsigned EFI binary. Typically this is used in order
to bootstrap a systems keys from a system (which is exatly what we'll be doing)

Next go to `General -> Advanced Boot Options` and make sure that everything is
disabled. Particularly Legacy Boot as it would enable to execute old unsigned
bootcode which could be harmful (and outdated).

Next go to `General -> Boot Sequence`. Under Boot Sequence go through the list
of options one-by-one by ticking the box and then press `Delete Boot Entry`.

### Password Protection

Surely we'd want to password protect our UEFI user interface as well, in order
to avoid someone exporting or replacing our SecureBoot keys.

Go to `Security -> Admin Password` and follow the outlined procedure to setup
an admin password. This will be required everytime you try to enter the
interface. Make sure that this password is complex and store it somewhere safe,
if you loose this access there's no turning back... Or is there?

Go to `Security -> Master Password Lockout`. The Master Password is actually a
password that Dell can provide you in the case of a lockout from the user
interface. I received mine by providing my System Number (combination of
Service Tag and the BIOS version suffix) and some evidence of ownership.

This might be open for Social Engineering, however, the password generation
scheme has been reverse engineered for previous EFI versions. At the time of
writing I couldn't find any working tools for this version, however, it's not
to say that it doesn't exist.

Given this information, if you feel secure with your Admin Password locked away
and made sure that you've written it down correctly you can and tick
`Enable Master Password Lockout`.

Next, go to `General -> UEFI Boot Path Security` and choose the `Always`
option. This will ensure that if someone tries to boot any other path than the
one given it will asked for the Admin Password (that we just set).

This is for if you want to have that additional layer of security that requests
a UEFI password on every boot, it's called a System Password and is set through
`Security -> System Password`. Follow the same procedure as with the Admin
Password.

# Installation process

For this guide we will use this partitio scheme:
```
/dev/nvme0n1p1  EFI System Partiton  /boot  260Mb
/dev/nvme0n1p2  Linux Partition      /      Rest of Disk Encrypted
```

I also don't separate the /boot and /boot/EFI partitions as is done by
[cryptboot](https://github.com/xmikos/cryptboot). The rationale behind is to
make an [Evil Maid](https://www.schneier.com/blog/archives/2009/10/evil_maid_attac.html) 
attack more difficult. However, as we've already setup an Admin Password that
makes it difficult to boot an alternative media I don't find that to much of a
risk (unless the Evil Maid herself has gained access to your Admin Password).

From here on, I'll outline each step that we would like to take extra care of.

## Partitioning

We'll go with a /boot partiton of 260MB, the rest we'll leave for our `/`
filesystem.

Enter `# gdisk /dev/nvme0n1` and create a new partition with `n`. First sector
we'll leave as is, and on last sector type `+260M` to specify the size.
For type we'll enter the hex code `EF00` which is the partition type of EFI
System.

Next press `n` again and simply Enter through the process to make it maximum
size and Linux standard partition.

Next up, we'll format the boot partiton to a FAT32 partition by doing `# mkfs.fat
-F32 /dev/nvme0n1p1`, this won't take long.

Now we're left to configure and encrypt our root system:
```
# cryptsetup -y -v luksFormat /dev/nvme0n1p2
# cryptsetyp open /dev/nvme0n1p2 cryptroot
# mkfs.ext4 /dev/mapper/cryptroot
```

When it asks for a password make sure that it's again a complex and secure
password and store it somewhere safe. You'll use it at least once in this
setup!

After we've setup the TPM 2.0 encryption we'll have the option to either
discard this password or keep it for recovery purposes.

Next, we'll want to mount everything

```
# mount /dev/mapper/cryptroot /mnt
# mkdir /mnt/boot
# mount /dev/nvme0n1p1 /mnt/boot
```

There, continue with the guide until we'll reach the next step which is to
install our system.

## Installing the system

This will around the time when we'll run `pacstrap`, however we'll want some
more packages than the base ones.

I'll explain each package and why, but for now run
```
# pacstrap /mnt base linux-hardened linux-firmware efibootmgr efitools \
  sbsigntools openssl git tpm2-{abrmd,tools,tss} networkmanager vim curl \
  cryptsetup
```

First of all, we'll use `linux-hardened` over `linux`, if you disagree than
that's fine. `efibootmgr` is a utility used to configure UEFI Boot Sequence
and entries, which we'll use to enable EFISTUB booting.

`efitools` enables us to inspect our efi variables, but more importantly to
load our own SecureBoot keys into the firmware. `sbsigntools` is the tool used
to sign our kernel firmware with our SecureBoot keys. The tpm2 stack consists
of a kernel mode, a daemon and client tools. The rest of the tools are utility
tools I'm sure you're aware of already.

## During chroot

Follow the most part of the guide in terms of configuring the environment, once
done place your focus on this part of the guide.


.... Okay, done? Let's get to it.
Install the package and let's get jiggy with our configuration!

### Generating SecureBoot keys

I'll leave you with all the commands and I'll explain everything afterwards,
trust me on this.

```
# mkdir /etc/efi-keys
# cd /etc/efi-keys
# chmod 700 .
# openssl req  -new -x509 -newkey rsa:2048 -subj "/CN=Primary Key/" \
  -keyout PK.key -out PK.crt -days 3650 -nodes sha256
# openssl req  -new -x509 -newkey rsa:2048 -subj "/CN=Key Exchange Key/" \
  -keyout PK.key -out PK.crt -days 3650 -nodes sha256
# openssl req  -new -x509 -newkey rsa:2048 -subj "/CN=Signature Database/" \
  -keyout PK.key -out PK.crt -days 3650 -nodes sha256
# uuidgen --random > GUID
# cert-to-efi-sig-list -g $(cat GUID) PK.crt PK.esl
# cert-to-efi-sig-list -g $(cat GUID) KEK.crt KEK.esl
# cert-to-efi-sig-list -g $(cat GUID) db.crt db.esl
# sign-efi-sig-list -k PK.key -c PK.crt PK.esl PK.auth
# chmod 0400 *.{key,auth}
```

The first three lines should be rather self-explainator, so let's skip those.

The `openssl` command generates three individual X509 certificates with
respective 2048-bit RSA keys. They are set to expire in 10 years from the date
of creation.

We'll generate a GUID that will serve as the identifier and "owner" of the EFI
signature lists we'll generate. I won't go to much into detail except to say 
that the GUID must match between our KEK, db and PK signature lists.

Next we'll use `cert-to-efi-sig-list` to convert our X509 certificates into
EFI signature list files suitable to be imported into our UEFI firmware. This
is where our GUID comes into play. I'm not to sure about the nitty-gritty 
behind this identifier if I'm honest, but it's required.

Lastly before we'll move ahead is to sign our PK with an Authenticode header.
This is done with the `sign-efi-sig-list`. Basically our KEK and db files can
be enrolled as signature lists while we're in Setup Mode (which we are since we
removed all keys), however the PK cannot.

Let's get into these keys a bit before we continue, after all our system is
more secure if know what we're actually doing.

#### Primary Key (PK)
The Primary Key is essentially the master platform key. It's used to control
access to our KEK by signing it. Our UEFI system is able to verify the KEK by
verifying it against our PK. Most UEFI implementations allow only a single PK

#### Key Exchange Key (KEK)
The Key Exchange Key is used in a similar way as the PK but against our 
Authorized Signature Database. The KEK can consist of multiple keys from
different authorities. They can be used to sign the Signature Database or
binaries.

#### Authorized Signature Database (db)
The Authorized Signature Database holds a list of signatures for EFI binaries
or loadable ROMs that are authorized to load on this platform. There's more to
what is considered as a valid binary but I'll keep it simple for now.

There's also a Unauthorized Signature Database (dbx) which is similar to db but
the other way, basically in order to reject binaries.

### Enrolling our keys

We're done generating our keys, and now we need to enroll them into our
firmware:
```
# efi-updatevar -e -f KEK.esl KEK
# efi-updatevar -e -f db.esl db
# efi-updatevar -f PK.auth
```

This is pretty straightforward really, or should be. Notice however the
difference in parameters, the `-e` notes that the input file is a Signature
List and not a signed update. This works only in Setup Mode, meaning next time
we boot this won't be possible. The PK is updated as a signed update.

### Configuring sbupdate
`sbupdate` is a nifty little tool that'll help us sign our kernels after every
kernel update. However, it only exists in AUR so we'll to build the package
ourselves:

```
# git clone https://aur.archlinux.org/sbupdate-git.git
# cd sbupdate-git
# makepkg -fi
```

Next step is to update the configuration, use the editor of your choice and
edit `/etc/sbupdate.conf` with these settings:

```
KEY_DIR="/etc/efi-keys"
ESP_DIR="/boot"
OUT_DIR="EFI/Arch"
SPLASH="/usr/share/systemd/bootctl/splash-arch.bmp"
BACKUP=1
CMDLINE_DEFAULT=cryptdevice=UUID=<root_uuid>:cryptroot root=/dev/mapper/cryptroot ro console=tty1"
```

The DIR variables specify where sbupdate will place the signed firmware and
where the EFI keys we just generated can be found.

There's one thing to mention about CMDLINE_DEFAULT, however, <root_uuid> will
be unique to your machine hence it doesn't make sense to include anything here.
Replace it with the output of the command `blkid | grep /dev/nvme0n1p2 | cut -d' ' -f2'`

There's more options you might want to supply at the cmdline, I'll leave that
to you.

We can now run `sbupdate` to make sure everything's fine, it'll create an
initial firmware.

### Setting up a Boot Entry

What's left is to add our built Linux firmware into the boot manager, we'll do
use the `efibootmgr` tool for this:
`efibootmgr --create --disk /dev/nvme0n1 --part 1 --label "ArchLinux" --loader
"EFI\Arch\linux-hardened-signed.efi" --verbose`

It'll setup an entry called "ArchLinux" pointing to our newly signed EFI file.

### Setting up mkinitcpio hooks for LUKS encryption

Our initcpio needs to be able to mount our encrypted partition, as instructed
by the Arch wiki page, edit `/etc/mkinitcpio.conf` and make sure HOOKS looks
like:

`HOOKS=(base udev autodetect keyboard keymap consolefont modconf block encrypt filesystems fsck)`

Next run `mkinitcpio -P`, this should also run the sbupdate hooks and update
our firmware yet again.

Next it's time for reboot, hopefully your freshly installed system will boot
and will be in secureboot mode.

### Setting up TPM 2 decryption (After reboot)

In order to be able to have the TPM 2.0 decrypt our root system we'll
need to add another key that we can load into the module. Let's generate a 32
byte key and add it to our encrypted partition:
```
dd if=/dev/random of=/root/secret.bin bs=32 count=1
cryptsetup luksAddKey /dev/nvme0n1p2 /root/secret.bin
``` 

That's it, next follows a set of tpm2 command which will create the required
context and objects that 's loaded into the context at address `0x81000000`
```
tpm2_createpolicy --policy-pcr -l sha1:0,7 -L policy.digest
tpm2_createprimary -C e -g sha1 -G rsa -c primary.context
tpm2_create -g sha256 -u obj.pub -r obj.priv -C primary.context -L policy.digest -a "noda|adminwithpolicy|fixedparent|fixedtpm" -i /root/secret.bin
tpm2_load -C primary.context -u obj.pub -r obj.priv -c load.context
tpm2_evictcontrol -C o -c load.context 0x81000000

rm load.context obj.priv obj.pub policy.digest primary.context
```

Next up we'll need to add these two files, it's slightly modified from pawitps
github repository:

/etc/initcpio/install/encrypt-tpm2:
```
#!/bin/sh

build() {
	local mod

	add_module "tpm_crb"
	add_module "tpm_tis"
	add_module "tpm_tis_core"
	add_module "tpm"

	add_binary "tpm2_unseal"
	add_binary "/usr/lib/libtss2-tcti-device.so"

	add_runscript
}

help() {
	cat <<HELPEOF
This hooks allows for reading the encryption key from TPM.
HELPEOF
}

```

/etc/initcpio/hooks/encrypt-tpm2:
```
#!/usr/bin/ash

run_hook() {
	modprobe -a q tpm_crb >/dev/null 2>&1
	tpm2_unseal -c 0x81000000 -p pcr:sha256:0,7 -o /crypto_keyfile.bin
}
```

Next add `encrypt-tpm2` in `/etc/mkinitcpio.conf` in the HOOKS array, before
`encrypt`.

And now we're done! Voilá!

Right, this became quite long. If you managed this whole way, kudos!

# Sources
[Full Disk Encryption on Arch Linux backed by TPM
2.0](https://medium.com/@pawitp/full-disk-encryption-on-arch-linux-backed-by-tpm-2-0-c0892cab9704A)
[The Correct Way to use Secure Boot on
Linux](https://medium.com/@pawitp/the-correct-way-to-use-secure-boot-with-linux-a0421796eade)
[cryptboot @ github](https://github.com/xmikos/cryptboot)
[Secure Boot @
ArchWiki](https://wiki.archlinux.org/index.php/Unified_Extensible_Firmware_Interface/Secure_Boot)
[sbupdate @ github](https://github.com/andreyv/sbupdate)
[Disk Encryption @ tpm2-software](https://tpm2-software.github.io/2020/04/13/Disk-Encryption.html)
