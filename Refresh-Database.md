# Lets try refreshing database or you can say restore database from server1/vm1 to server2/vm2.

**VM1 - Azad**

**VM2 - oracle96**

## In VM1

<img width="941" height="640" alt="image" src="https://github.com/user-attachments/assets/733bb13c-550e-4a16-992c-b8bf5f58a8ec" />


## In VM2

<img width="872" height="653" alt="image" src="https://github.com/user-attachments/assets/db34feaa-319e-4ba2-a681-c383343e3932" />


**On checking, we have ORCL and PROD in VM1 and**
**only ORCL in VM2.**

**So, lets restore PROD from VM1 to VM2.**

# In VM1 

## Step 1: We need to take backup of PROD database with archivelogs

<img width="626" height="86" alt="image" src="https://github.com/user-attachments/assets/2f1e5024-40f5-4853-91b9-0473c189bd93" />

<img width="1007" height="211" alt="image" src="https://github.com/user-attachments/assets/21af1512-3320-4db4-bd37-6b1b3f95c3fd" />

<img width="886" height="780" alt="image" src="https://github.com/user-attachments/assets/762438f8-b1f4-4bf3-a487-128017287740" />

**To verify the backup files.**

<img width="857" height="256" alt="image" src="https://github.com/user-attachments/assets/5c804ccc-9551-4a6c-a284-db2c6ceb0353" />


## Step 2: Copy these backup files in the shared folder of VM.

**First determine the shared folders for these VM1**

**It's '/media/sf_Software1'**

**In VM1,**

<img width="987" height="351" alt="image" src="https://github.com/user-attachments/assets/bdfc96a3-aa53-4473-ad12-c1a247c060b0" />

**In VM2,**

<img width="987" height="297" alt="image" src="https://github.com/user-attachments/assets/f3bf828c-d0b6-43ea-8cec-fd5c8a1014a6" />


**Lets copy the backup files in '/media/sf_Software1'.**

<img width="773" height="51" alt="image" src="https://github.com/user-attachments/assets/4afcf7b0-10a3-4482-9101-b94eccc29aee" />

**To verify,**

<img width="1175" height="207" alt="image" src="https://github.com/user-attachments/assets/b756a5f3-dfdf-43ed-863c-76f40cf5b132" />


## Step 3: copy password file to shared folder of VM.

<img width="1000" height="347" alt="image" src="https://github.com/user-attachments/assets/cb18a707-6d58-4a8a-8c79-420caad5a0e3" />

<img width="762" height="26" alt="image" src="https://github.com/user-attachments/assets/69582781-4abc-4d31-a3a0-eb97e93f26af" />

**To verify,**

<img width="1162" height="231" alt="image" src="https://github.com/user-attachments/assets/bc705355-f6dd-439a-88c4-cf01cbe8b7a1" />


# In VM2,



