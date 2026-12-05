# Linux-IPC-Semaphores
Ex05-Linux IPC-Semaphores

# AIM:
To Write a C program that implements a producer-consumer system with two processes using Semaphores.

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux Process API - Sempahores

### Step 3:

Execute the C Program for the desired output. 

# PROGRAM:

## Write a C program that implements a producer-consumer system with two processes using Semaphores.

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include <sys/sem.h>
#include <sys/wait.h>

int main()
{
    int shmid, semid;
    int *buffer;

    shmid = shmget(IPC_PRIVATE, sizeof(int),  IPC_CREAT | 0666);
    buffer = (int *)shmat(shmid, NULL, 0);

    semid = semget(IPC_PRIVATE, 2, IPC_CREAT | 0666);

    semctl(semid, 0, SETVAL, 1);
    semctl(semid, 1, SETVAL, 0);

    pid_t pid = fork();

    if (pid == 0)
    {
        struct sembuf wait_op = {0, -1, 0};
        struct sembuf signal_op = {1, 1, 0};

        semop(semid, &wait_op, 1);

        printf("Consumer consumed: %d\n", *buffer);

        semop(semid, &signal_op, 1);
    }
    else
    {
        struct sembuf wait_op = {1, -1, 0};
        struct sembuf signal_op = {0, 1, 0};

        printf("Producer producing data...\n");

        *buffer = 100;

        printf("Producer produced: %d\n", *buffer);

        semop(semid, &signal_op, 1);

        wait(NULL);

        semctl(semid, 0, IPC_RMID);
        shmctl(shmid, IPC_RMID, NULL);
    }

    return 0;
}


## OUTPUT

<img width="771" height="348" alt="image" src="https://github.com/user-attachments/assets/92a469df-5e53-4835-9592-aca5b5abc473" />


# RESULT:
The program is executed successfully.
