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
