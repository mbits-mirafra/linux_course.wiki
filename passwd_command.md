# **passwd**

The passwd command is used to changes passwords for user accounts.  
A normal user may only change the password for their own account, while the superuser may change the password for any account.  
passwd also changes the account or associated password validity period. This task is achieved through calls to the Linux-PAM and libuser API.  


passwd  [-k]  [-l] [-u [-f]] [-d] [-e] [-n mindays] [-x maxdays] [-w warndays] [-i inactivedays] [-S] [--stdin] [username]

passwd variations:

## **passwd -k username**


## **passwd -l username**

## **passwd -u username**

## **passwd -d username**

## **passwd -e username**

## **passwd -n no of days username**

## **passwd -x no of days username**

## **passwd -w no of days username**

## **passwd -i no of days username**  

  
![passwd-i-final](https://user-images.githubusercontent.com/110411714/185067893-eb6367c7-2076-4255-bc36-1c6eb0eafc8b.png)

          Fig-

## **passwd -S username**

shows the account evans was created on 7th September 2020 and has a password set with SHA512 encryption.  

![passwd-s-final](https://user-images.githubusercontent.com/110411714/185066270-e4e24a86-a759-4f1e-ac9d-5da5691f6f9e.png)

          Fig-
