# **Welcome to the _Open Kloud Krypt_ wiki!**

# Introduction

This project was recently (January 2016) started to create an open source solution that allows to transparently store files/data on existing cloud services. The project lead resides in Graz/AT, but participants from all over the world are welcome to join in any time.

# Motivation

The obvious motivation of this project is that latest since the NSA-Snowden uproar nobody can be so sure any more how safe data in the cloud - or on its way in and out - is any more. So we think, an additional layer of security is highly necessary.

# Short Overview

To describe the basic idea in a little more detail, lets go with an example:

* You want to store a file holding sensitive data in the cloud (either as a backup or to synchronize it to another of your devices).
* You copy this file to a special _Open Kloud Krypt_ Folder for your cloud storage provider on your local harddrive (as you already might have such a special folder for your cloud storage provider like DropBox, GoogleDrive, OneDrive...).
* In the background _Open Kloud Krypt_ automatically creates an AES-256 encrypted version of the file in the special folder of your cloud storage provider.
* The cloud storage provider's software finally uploads the encrypted file into the cloud. So you end up with your local unencrypted original version of your file on your harddrive as well as an encrypted version of it as well on your harddrive as also in the cloud storage.
* When you later log into your other computer that is identically configured as the computer before, the cloud storage provider's software will - as always - download the new encrypted file and store it in the special folder of your cloud storage provider.
* The _Open Kloud Krypt_ installed on the machine will then identify this new encrypted file and decrypt it directly into the special _Open Kloud Krypt_ Folder for your cloud storage provider on your local harddrive.
* And there you are: Finally your sensitive data made it safely through the cloud. In the cloud it was always highly encrypted and also your encryption key or password was never sent across the Internet or stored anywhere online!

# Important Features

_Open Kloud Krypt_ is not the first software to provide this kind of functionality, as obviously the need of such a software is becoming clearer month by month. But _Open Kloud Krypt_ is intended to stick out from the competition by providing the following key features and qualities:

* **Open Source - 1**: The whole source code will we freely available to the whole Internet Community can double check that there are no government back-doors or secret data transmissions that are going anywhere.
* **Open Source - 2**: Being open source it is also possible to have a very precise look onto the most sensitive parts of the software: The encryption APIs being used. Bringing in the whole security community worldwide we want to ensure that we are going to use the most reliable and secure APIs to do the encryption magic. (There are a couple of AES-256 implementations around - some maybe more "government" driven then others...!)
* **Open Source - 3**: Making the software open source will also enable all developers world-wide interested in this project to participate. So the team quite likely will grow and the performance as well.
* **GPL 2.0**: Being licensed under the GPL 2.0 ensures that anybody who clones the code and adds or modifies code parts must hand back those additions and modifications to the community so they can optionally be included into the official version.
* **Standardized**: To make it as easy as possible for other developers to integrate with _Open Kloud Krypt_ we plan to clearly specify concepts and interfaces. Also a clearly documented API might emerge to allow the coding of plugins or extensions later on.
* **Free**: Being Open Source it would already make not too much sense to sell the software. But to make this fully clear: This software is going to be free of any charges at any time now and in the future.
* **Easy to use**: Some competitors might be already good in that. But beside security the usability will be our next important concern. For novice users it should be as easy and straight forward as possible to install and use this software. Especially the elementary steps should be clear and easy to perform. - Please keep in mind that this project might quite likely go though an initial prove-of-concept phase, where usability might be lower for the sake of time being spent on this phase.

# Technical Details

* **Windows/Max/Linux**: Currently the plan is to release clients for these three platforms. Mobile clients might follow - maybe the community will step in on this! ;)
* **Java/Scala**: In this very early phase of the project the assumption is that most of the code will be either written in Java or Scala. Depending on the results of the initial prove-of-concept phase and the UI concept phase we will see, if all the technical as well as the UI requirements can be sufficiently satisfied. Optionally bringing in platform dependent code  in other programming languages might become necessary - especially for an optimal integration into the operating system.
* **AES-256**: So far the plan is to use a symmetric encryption technology called AES-256. (see [this Wikipedia article for details](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)) 256 stands for the key length of 256 bit. Currently (2014/2015) even the version with 128 bit key size is considered safe. The 256 bit key size is even called an "overkill". Symmetric encryption methods also have the advantage to be faster then asymmetric methods with the identically safety.
* **File-Sharing**: To be able to share an encrypted file (or better the whole set of encrypted files), it will be necessary to create one AES key per file and encrypt the key with a user's public key. All encrypted AES keys will form a part of the header of the corresponding file. So to decrypt a file the user will look for the AES key encrypted with his public key and decrypt the key using his private key. Then he can decrypt the content of the file using the AES key.
* ~**Password based key derivation**: To render it unnecessary to remember or safely transfer a 256 bit key from one computer to another, the idea is to use a so called "Key derivation function" to create a safe AES-key from a (not necessarily secure) user name (used as "salt") and a password entered by the user. So in the end these two keep all your data safe. So choose them carefully and keep them as safe as you want your data to be! (see [this Wikipedia article for details](https://en.wikipedia.org/wiki/Key_derivation_function))~

# Competition

This section should list all competition found on the internet. It's always good to know you competition. ;) If anybody finds an additional solution that I missed, please let me know. Thank you!

* [**Boxcryptor:**](https://www.boxcryptor.com) Implements quite closely the principle idea of _Open Kloud Krypt_ but as a commercial closed source software with a yearly payment plan.
* [**Cloudfogger:**](https://www.cloudfogger.com/en/) Free but not open source solution. Seems to be closed source. Uses a centralized web based "Cloudfogger" account. (At least some interesting approaches related to file sharing can be found [here](http://support.cloudfogger.com/index.php?/Knowledgebase/Article/View/13/7/what-type-of-encryption-does-cloudfogger-use)!)
* **FineCrypt:** seems to put all files into a common file/db-structure that blows up the amount of necessary file synchronization

# Not really competitition

This section lists other (more or less cloud based) encryption solutions that (from my pov) differ too much from _Open Kloud Krypt's_ approach to be counted as competition:

* [**TrueCrypt:**](http://truecrypt.sourceforge.net/) Terminated free ware to encrypt whole partitions on a Windows system.