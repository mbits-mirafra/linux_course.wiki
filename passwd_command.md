# **passwd**

The passwd command is used to changes passwords for user accounts.  
A normal user may only change the password for their own account, while the superuser may change the password for any account.  
passwd also changes the account or associated password validity period. This task is achieved through calls to the Linux-PAM and libuser API.  


passwd  [-k]  [-l] [-u [-f]] [-d] [-e] [-n mindays] [-x maxdays] [-w warndays] [-i inactivedays] [-S] [--stdin] [username]

## **Cheat Sheet for all variations of "passwd" commands:**

| **passwd commands with different variations**     | **description**                                                                      | 
|:-----------------------------------------------|:-------------------------------------------------------------------------------------|
[passwd -l username](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd-directory_name) | Get into the particular directory.
[cd ..](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd-) | Go back to previous directory.
[cd dir_1/dir_2](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd-dir_1dir_2) | Get into the directory which is inside other directory using path.
[cd ~](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd--1) | Directly goes to the home directory.
[cd /](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd--2) | Directly goes to the root directory.
[cd -](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd--) | Jump back to the previous state (i.e, where you came from).
[cd -p directory_name](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd--p-directory_name) | Get into the directory and Displays the path of the directory where you go.
[cd directory\ name](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd-directory-name) | Get into the directory which has a space in its name.

## **passwd -k username**

## **passwd -l username**

The -l option is used to lock the password of a specified account, and it is available to root only. The result is that the user cannot use the password to log in to the system but can use other means such as SSH public key authentication.

![passwd-l-final](https://user-images.githubusercontent.com/110411714/185076007-d10b13e2-de2e-41ae-9c1e-27409c010ebb.png)

          Fig-

## **passwd -u username**

![passwd-u-final](https://user-images.githubusercontent.com/110411714/185075746-c7be9ae7-f94d-41a3-8ffb-e99ef570ce40.png)

          Fig-

## **passwd -d username**

This is a quick way to delete a password for an account.  

![passwd-d-final](https://user-images.githubusercontent.com/110411714/185082963-a0d9299e-ef6b-434f-938e-e0cfefdc6742.png)

          Fig-

## **passwd -e username**

This is a quick way to expire a password for an account. The user will be forced to change the password during the next login attempt.

![passwd-e-final](https://user-images.githubusercontent.com/110411714/185083824-f209be60-84a3-4336-8ac1-64f371186f50.png)

          Fig-

## **passwd -n no of days username**

This sets the number of days before a password can be changed. By default, a value of zero is set, which indicates that the user may change their password at any time.

![passwd-n-final](https://user-images.githubusercontent.com/110411714/185082040-29766b2f-8e9d-4002-b49b-ee231011dcd5.png)

          Fig-

This means user2 cannot change its own password until 10 days have passed.

To confirm the password setting made with the -n option above, run the following command:

The value of 10 after the date indicates the minimum number of days until the password can be changed.

![passwd-n1-final](https://user-images.githubusercontent.com/110411714/185084287-4463cba1-f651-4bbd-80db-1fc629637f5e.png)

          Fig-

## **passwd -x no of days username**

This means after 90 days, the password is required to be changed.

Confirm the setting with passwd -S user1
The value of 90 after 10 indicates the maximum password lifetime.

![passwd-x-final](https://user-images.githubusercontent.com/110411714/185076786-5eb101a4-d363-4b30-a3d8-79400a6c12cf.png)

          Fig-

![passwd-x1-final](https://user-images.githubusercontent.com/110411714/185081572-c570b9ba-7619-4d5e-999a-40142c87e638.png)

           Fig-

## **passwd -w no of days username**

This will set the number of days in advance the user will begin receiving warnings that the password will expire.
This means the user will receive warnings that the password will expire 7 days before the expiration.

![passwd-w-final](https://user-images.githubusercontent.com/110411714/185085232-3065e3fa-360f-4011-9043-455932817e5e.png)

          Fig-

## **passwd -i no of days username**

This option is used to disable an account after the password has been expired for a number of days. After a user account has had an expired password for INACTIVE days, the user may no longer sign on to the account.
This means after a user account has had an expired password for 5 days, the user may no longer sign on to the account.

![passwd-i-final](https://user-images.githubusercontent.com/110411714/185084987-734efd42-4b32-4254-b719-6f91549194fd.png)

          Fig-

## **passwd -S username**

shows the account evans was created on 7th September 2020 and has a password set with SHA512 encryption.  

The output above shows the account evans was created on 7th September 2020 and has a password set with SHA512 encryption.

![passwd-s-final](https://user-images.githubusercontent.com/110411714/185084682-4f5f85b7-d4cf-4394-9b85-6d86093fa579.png)

          Fig-
