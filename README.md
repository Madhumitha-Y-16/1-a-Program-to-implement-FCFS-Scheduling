# 1-a-Program-to-implement-FCFS-Scheduling

## AIM
To implement the First Come First Serve (FCFS) CPU Scheduling Algorithm and calculate the Waiting Time and Turnaround Time for each process.

## ALGORITHM
1. Start the program.
2. Read the number of processes.
3. Enter the burst time for each process.
4. Set the waiting time of the first process to 0.
5. Calculate the waiting time of each subsequent process using  Waiting Time = Previous Waiting Time + Previous Burst Time
6. Calculate the turnaround time of each process using Turnaround Time = Waiting Time + Burst Time
7. Calculate the average waiting time and average turnaround time.
8. Display the process details along with the calculated times.
9. Stop the program.

## PROGRAM
```
#include <stdio.h>
int main()
{
    int n, i;
    int bt[20], wt[20], tat[20];
    float avg_wt = 0, avg_tat = 0;
    printf("Enter the number of processes: ");
    scanf("%d", &n);
    printf("Enter burst time for each process:\n");
    for(i = 0; i < n; i++)
    {
        printf("P%d: ", i + 1);
        scanf("%d", &bt[i]);
    }
    wt[0] = 0;
    for(i = 1; i < n; i++)
    {
        wt[i] = wt[i - 1] + bt[i - 1];
    }
    for(i = 0; i < n; i++)
    {
        tat[i] = wt[i] + bt[i];
        avg_wt += wt[i];
        avg_tat += tat[i];
    }
    avg_wt = avg_wt / n;
    avg_tat = avg_tat / n;
    printf("\nProcess\tBurst Time\tWaiting Time\tTurnaround Time\n");
    for(i = 0; i < n; i++)
    {
        printf("P%d\t%d\t\t%d\t\t%d\n", i + 1, bt[i], wt[i], tat[i]);
    }
    printf("\nAverage Waiting Time = %.2f", avg_wt);
    printf("\nAverage Turnaround Time = %.2f\n", avg_tat);
    return 0;
}
```

## OUTPUT:
<img width="599" height="503" alt="Screenshot 2026-08-08 083722" src="https://github.com/user-attachments/assets/2b68eb0e-37de-43e4-8c9d-562c3625c93d" />

## RESULT:
Thus the FCFS CPU Scheduling Algorithm was successfully implemented, and the waiting time, turnaround time, average waiting time, and average turnaround time were calculated.
