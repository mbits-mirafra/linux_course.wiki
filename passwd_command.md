# **passwd**

The passwd command is used to changes passwords for user accounts.  
A normal user may only change the password for their own account, while the superuser may change the password for any account.  
passwd also changes the account or associated password validity period. This task is achieved through calls to the Linux-PAM and libuser API.  


passwd  [-k]  [-l] [-u [-f]] [-d] [-e] [-n mindays] [-x maxdays] [-w warndays] [-i inactivedays] [-S] [--stdin] [username]

passwd variations:

## **passwd -k username**


## **passwd -l username**

![passwd-l-final](https://user-images.githubusercontent.com/110411714/185076007-d10b13e2-de2e-41ae-9c1e-27409c010ebb.png)

## **passwd -u username**

![passwd-u-final](https://user-images.githubusercontent.com/110411714/185075746-c7be9ae7-f94d-41a3-8ffb-e99ef570ce40.png)

## **passwd -d username**

![passwd-x-final](https://user-images.githubusercontent.com/110411714/185075040-f06af381-8ec6-4c9c-9e94-427ca2db3cbe.png)

## **passwd -e username**

![passwd-e-final (2)](https://user-images.githubusercontent.com/110411714/185074683-a8dec4f1-5cef-4139-928e-04db4e8ed3ca.png)

## **passwd -n no of days username**

![passwd-n-final](https://user-images.githubusercontent.com/110411714/185073715-e0d7753a-bb61-4e57-89b9-5cdcc8d4278b.png)

![passwd-n1-final](https://user-images.githubusercontent.com/110411714/185074264-c73d70b0-dba3-4efe-a098-8e741778ac73.png)

## **passwd -x no of days username**

![passwd-x-final](https://user-images.githubusercontent.com/110411714/185072840-3158ecf3-ced0-4e10-986c-3733b67bb072.png)

![passwd-x1-final](https://user-images.githubusercontent.com/110411714/185073264-5478c15f-97d8-4765-ac85-bfb65831883b.png)

## **passwd -w no of days username**

![passwd-w-final (2)](https://user-images.githubusercontent.com/110411714/185069744-6759ccd6-2a2a-42f7-887b-8e860f029425.png)

          Fig-

## **passwd -i no of days username**

hi  

![passwd-i-final](https://user-images.githubusercontent.com/110411714/185069153-af2aaee3-70f8-4822-a84b-bc480c2a7330.png)

          Fig-

## **passwd -S username**

shows the account evans was created on 7th September 2020 and has a password set with SHA512 encryption.  

![passwd-s-final](https://user-images.githubusercontent.com/110411714/185066270-e4e24a86-a759-4f1e-ac9d-5da5691f6f9e.png)

          Fig-
