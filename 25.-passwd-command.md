# **passwd Command**

The passwd command is used to changes passwords for user accounts.  
A normal user may only change the password for their own account, while the superuser may change the password for any account.  
passwd also changes the account or associated password validity period. This task is achieved through calls to the Linux-PAM and libuser API.  


passwd  [-k]  [-l] [-u [-f]] [-d] [-e] [-n mindays] [-x maxdays] [-w warndays] [-i inactivedays] [-S] [--stdin] [username]


## **Cheat Sheet for all variations of "passwd" commands:**

| **passwd commands with different variations**     | **description**                                                                      | 
|:-----------------------------------------------|:-------------------------------------------------------------------------------------|
[passwd -S user](https://github.com/muneeb-mbytes/linux_course/wiki/passwd_command#passwd--s-user) | 
[passwd -l user](https://github.com/muneeb-mbytes/linux_course/wiki/passwd_command#passwd--l-user) | Used to lock the password of a specified account, and it is available to root only.
[passwd -u user](https://github.com/muneeb-mbytes/linux_course/wiki/passwd_command#passwd--u-user) | Used to unlock the password.
[passwd -d user](https://github.com/muneeb-mbytes/linux_course/wiki/passwd_command#passwd--d-user) | Used to deletes the user password.
[passwd -e user](https://github.com/muneeb-mbytes/linux_course/wiki/passwd_command#passwd--e-user) | Used to expire a password for an user account
[passwd -n min_days user](https://github.com/muneeb-mbytes/linux_course/wiki/passwd_command#passwd--n-min_days-user) | Used to sets the minimum number of days before a password cannot be changed.
[passwd -x max_days user](https://github.com/muneeb-mbytes/linux_course/wiki/passwd_command#passwd--x-days-max_user) | Used to Set the maximum number of days a password remains valid.
[passwd -w days user](https://github.com/muneeb-mbytes/linux_course/wiki/passwd_command#passwd--w-days-user) |
[passwd -i days user](https://github.com/muneeb-mbytes/linux_course/wiki/passwd_command#passwd--i-days-user) | 


## **passwd -k user**

## **passwd -S user**

shows the account evans was created on 7th September 2020 and has a password set with SHA512 encryption.  

The output above shows the account evans was created on 7th September 2020 and has a password set with SHA512 encryption.

![passwd-s-final](https://user-images.githubusercontent.com/110411714/185084682-4f5f85b7-d4cf-4394-9b85-6d86093fa579.png)

          Fig-

## **passwd -l user**

The -l option is used to lock the password of a specified account, and it is available to root only.  
The result is that the user cannot use the password to log in to the system which means it does not disable the account but prevents the user from logging in using a password but can use other means such as SSH public key authentication.

![passwd-l-final](https://user-images.githubusercontent.com/110411714/185076007-d10b13e2-de2e-41ae-9c1e-27409c010ebb.png)

          Fig-2: Using of passwd -l command

## **passwd -u user**

This option is used to unlock the password.

![passwd-u-final](https://user-images.githubusercontent.com/110411714/185075746-c7be9ae7-f94d-41a3-8ffb-e99ef570ce40.png)

          Fig-3: Usage of passwd -u command

## **passwd -d user**

This option deletes the user password and makes the account password-less.

![passwd-d-final](https://user-images.githubusercontent.com/110411714/185082963-a0d9299e-ef6b-434f-938e-e0cfefdc6742.png)

          Fig-4: Usage of passwd -d command

## **passwd -e user**

This is a quick way to expire a password for an user account. Then the user will be forced to change the password during the next login attempt.

![passwd-e-final](https://user-images.githubusercontent.com/110411714/185083824-f209be60-84a3-4336-8ac1-64f371186f50.png)

          Fig-5: Usage of passwd -e command

## **passwd -n min_days user**

This sets the minimum number of days before a password cannot be changed. By default, a value of zero is set, which indicates that the user may change their password at any time.

![passwd-n-final](https://user-images.githubusercontent.com/110411714/185082040-29766b2f-8e9d-4002-b49b-ee231011dcd5.png)

          Fig-6: Usage of passwd -n command

In the above Fig-6 the user2 cannot change its own password until 10 days have passed.  
Now, run the **passwd -S user1** command To confirm the password setting made with the -n option above:  

![passwd-n1-final](https://user-images.githubusercontent.com/110411714/185084287-4463cba1-f651-4bbd-80db-1fc629637f5e.png)

          Fig-7: Using passwd -S command for confirmation

In the above Fig-7 the value of 10 after the date indicates the minimum number of days until a user cannot change the password.


## **passwd -x days user**

This command is used to Set the maximum number of days a password remains valid. After MAX_DAYS, the password is required to be changed.  
In below Fig-8 the user2 has to change the password after 90 days.  

![passwd-x-final](https://user-images.githubusercontent.com/110411714/185076786-5eb101a4-d363-4b30-a3d8-79400a6c12cf.png)

          Fig-8: Usage of passwd -x command

Now, run the **passwd -S user1** command To confirm the password setting made with the -x option above:  
The value of 10 befor 90 indicates the maximum password lifetime.  

![passwd-x1-final](https://user-images.githubusercontent.com/110411714/185081572-c570b9ba-7619-4d5e-999a-40142c87e638.png)

          Fig-9: Using passwd -S command for confirmation

## **passwd -w warn_days user**

This will set the number of days in advance the user will begin receiving warnings that the password will expire.  
In the below Fig-10 the user will receive warnings that the password will expire 7 days before the expiration.  

![passwd-w-final](https://user-images.githubusercontent.com/110411714/185085232-3065e3fa-360f-4011-9043-455932817e5e.png)

          Fig-10: Usage of passwd -w command

## **passwd -i inactive_days user**

This option is used to disable the user account after the inactive_days when password expires and the account will be deactivated.  
The user may no longer sign on to the account after deactivation.  
In the below Fig-11 the user account had an inactive_days limit of 5 days after that user will no longer can sign into the account.  

![passwd-i-final](https://user-images.githubusercontent.com/110411714/185084987-734efd42-4b32-4254-b719-6f91549194fd.png)

          Fig-11: Usage of passwd -i command

---

****To learn chmod command :**** https://github.com/muneeb-mbytes/linux_course/wiki/chmod-command
