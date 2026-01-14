# Lets perform refresh database or Restore database from server1/vm1 to server2/vm2.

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

## Step 1: Create directory name '/u02'.

<img width="372" height="25" alt="image" src="https://github.com/user-attachments/assets/1640abf7-9c4a-49be-9e35-d3b072eefc79" />

**Copy backup files from shared folder to this new directory '/u02'.**

<img width="1086" height="250" alt="image" src="https://github.com/user-attachments/assets/3edff822-da17-48d6-b987-4a69bc3ad2f0" />

**Now, lets give the ownership and permission to 'u02'.**

<img width="722" height="53" alt="image" src="https://github.com/user-attachments/assets/5273436f-f2ea-4a26-9545-09e346a670a2" />

**To verify,**

<img width="678" height="127" alt="image" src="https://github.com/user-attachments/assets/ea5e7f31-48e3-4a7d-b1be-0611e59f56c0" />

## Step 2: Set pre-requisite for 19c oracle

**Already done!**

## Step 3: Install oracle 19c software

**Already done!**

## Step 4: Create environment by using Vi editor.

<img width="467" height="32" alt="image" src="https://github.com/user-attachments/assets/2a0f884b-69ac-4799-993d-b0593729d54d" />

<img width="876" height="632" alt="image" src="https://github.com/user-attachments/assets/fc8b06c0-77a0-40a2-b40a-6c3a874baf36" />


## Step 5: Set environment.

<img width="536" height="77" alt="image" src="https://github.com/user-attachments/assets/d1e872fb-aaa0-45dd-9d70-2f70d0f87790" />

## Step 6: Restore spfile from backup file by using RMAN.

<img width="942" height="252" alt="image" src="https://github.com/user-attachments/assets/f1e32348-53d7-45c7-82e8-f5a1c4822a9f" />

<img width="1111" height="367" alt="image" src="https://github.com/user-attachments/assets/8b20207c-f764-4e53-b76e-e9b18f57e9e4" />

<img width="1372" height="305" alt="image" src="https://github.com/user-attachments/assets/e3d23838-a3f6-40b7-8d50-79276680d6e6" />

## Step 7: Create pfile from spfile as well as create directories of adump, control01 and control02

### In Terminal-2

<img width="862" height="511" alt="image" src="https://github.com/user-attachments/assets/07ffc09c-121b-4296-9195-d737efa18f14" />

**Go to dbs location and look for 'initprod.ora'**

<img width="793" height="448" alt="image" src="https://github.com/user-attachments/assets/93a8d534-8e84-4657-b110-072065650c94" />

**Now, we can get the paths of adump and control files.**

<img width="487" height="28" alt="image" src="https://github.com/user-attachments/assets/af0ec7d1-8a5a-49db-8315-a7c72856b443" />

<img width="1637" height="132" alt="image" src="https://github.com/user-attachments/assets/4aad44db-8cf8-4aac-a4a3-b6cfae7d31ee" />


**We can now create directories for these files.**

<img width="1622" height="28" alt="image" src="https://github.com/user-attachments/assets/33af9232-9aab-49b3-bf62-5aee6d789d6e" />

## Step 8: Shutdown the temporary instance which was created by RMAN.

<img width="326" height="131" alt="image" src="https://github.com/user-attachments/assets/19e383d2-6710-4f93-b45e-c6a15404c067" />

## Step 9: Startup nomount, it will starts from our spfile.

<img width="563" height="331" alt="image" src="https://github.com/user-attachments/assets/6d99b298-a60a-4268-b9cb-61af405e1f66" />

## Step 10: Restore control files from backup location.

<img width="1121" height="333" alt="image" src="https://github.com/user-attachments/assets/33bd694e-c29c-45c6-9bb1-8feafcd3e7e6" />

## Step 11: Alter the database in MOUNT mode.

<img width="360" height="152" alt="image" src="https://github.com/user-attachments/assets/2252c56e-5bc1-4a18-855a-cefff5e2a144" />

## Step 12: Start the Catalog with '/u02', to update the backup respository.

<img width="987" height="641" alt="image" src="https://github.com/user-attachments/assets/f7bb9a0b-831f-4b96-9771-04148bebd28e" />

## Step 13: Restore the database.

<img width="1522" height="510" alt="image" src="https://github.com/user-attachments/assets/bc730da1-ad67-4e24-bf6a-e0d983ecef78" />

## Step 14: Recover the database.

<img width="1622" height="653" alt="image" src="https://github.com/user-attachments/assets/0c8b5580-c176-46f2-9991-294d1af3782b" />

## Step 15: Now, alter database to OPEN mode by resetting logs.

<img width="445" height="128" alt="image" src="https://github.com/user-attachments/assets/7da36ab7-de2d-44c3-ae2a-d23fab78c707" />

**This covers all the steps to restore database from one VM1 to another VM2.**

**To verify,**

<img width="870" height="586" alt="image" src="https://github.com/user-attachments/assets/86a2ecb9-c335-416c-a51f-8101d402c366" />


# One more thing, we have already created backup of password file of PROD database.

**Lets copy that password file to dbs location.**

<img width="1073" height="197" alt="image" src="https://github.com/user-attachments/assets/5e3bb4a5-99c2-4d04-b607-fbbf427bc3a3" />

<img width="1007" height="27" alt="image" src="https://github.com/user-attachments/assets/eb754cb1-3c05-47fe-98d0-a4d85061e10d" />

**To verify,**

<img width="851" height="501" alt="image" src="https://github.com/user-attachments/assets/b02b9c81-08b2-4b77-bb17-a4e9e1a37994" />

