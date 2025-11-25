Program 5: Write a MPI Program to demonstration of MPI_Send and MPI_Recv.
#include <mpi.h>
#include <stdio.h>
int main(int argc, char** argv) {
int rank, size;
int number;
MPI_Init(&argc, &argv); // Initialize MPI environment
MPI_Comm_rank(MPI_COMM_WORLD, &rank); // Get current process ID
MPI_Comm_size(MPI_COMM_WORLD, &size); // Get total number of processes
if (size < 2) {
if (rank == 0) {
printf("This program requires at least 2 processes.\n");
}
MPI_Finalize();
return 0;
}
if (rank == 0) {
number = 100; // Message to send
printf("Process 0 sending number %d to Process 1\n", number);
MPI_Send(&number, 1, MPI_INT, 1, 0, MPI_COMM_WORLD);
} else if (rank == 1) {
MPI_Recv(&number, 1, MPI_INT, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
printf("Process 1 received number %d from Process 0\n", number);
}
MPI_Finalize(); // Clean up the MPI environment
return 0;
}







Program 6: Write a MPI program to demonstration of deadlock using point to point communication
and avoidance of deadlock by altering the call sequence
#include <mpi.h>
#include <stdio.h>
int main(int argc, char** argv) {
int rank, size, data = 0;
MPI_Init(&argc, &argv);
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Comm_size(MPI_COMM_WORLD, &size);
if (size < 2) {
printf("This program requires at least 2 processes.\n");
MPI_Abort(MPI_COMM_WORLD, 1);
}
if (rank == 0) {
// Rank 0 sends first, then receives
MPI_Send(&data, 1, MPI_INT, 1, 0, MPI_COMM_WORLD);
printf("Process 0 sent data to Process 1\n");
MPI_Recv(&data, 1, MPI_INT, 1, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
printf("Process 0 received data from Process 1\n");
} else if (rank == 1) {
// Rank 1 receives first, then sends
MPI_Recv(&data, 1, MPI_INT, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
printf("Process 1 received data from Process 0\n");
MPI_Send(&data, 1, MPI_INT, 0, 0, MPI_COMM_WORLD);
printf("Process 1 sent data to Process 0\n");
}
MPI_Finalize();
return 0;
}





Program 7: Write a MPI Program to demonstration of Broadcast operation
#include <mpi.h>
#include <stdio.h>
int main(int argc, char** argv) {
int rank, size;
int data; // The data to broadcast
MPI_Init(&argc, &argv); // Initialize MPI environment
MPI_Comm_rank(MPI_COMM_WORLD, &rank); // Get the rank of the process
MPI_Comm_size(MPI_COMM_WORLD, &size); // Get the number of processes
if (rank == 0) {
data = 42; // Root process sets the data
printf("Process %d is broadcasting data = %d\n", rank, data);
}
// Broadcast the data from process 0 to all processes
MPI_Bcast(&data, 1, MPI_INT, 0, MPI_COMM_WORLD);
// All processes print the received data
printf("Process %d received data = %d\n", rank, data);
MPI_Finalize(); // Finalize the MPI environment
return 0;
}




Program 8: Write a MPI Program demonstration of MPI_Scatter and MPI_Gather.
#include <stdio.h>
#include <mpi.h>
int main(int argc, char** argv) {
int rank, size;
int send_data[4] = {10, 20, 30, 40}; // Only root (rank 0) uses this fully
int recv_data;
MPI_Init(&argc, &argv);
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Comm_size(MPI_COMM_WORLD, &size);
// Scatter 1 int from root to all processes
MPI_Scatter(send_data, 1, MPI_INT, &recv_data, 1, MPI_INT, 0, MPI_COMM_WORLD);
printf("Process %d received: %d\n", rank, recv_data);
// Each process increments its value
recv_data += 1;
// Gather updated values at root
MPI_Gather(&recv_data, 1, MPI_INT, send_data, 1, MPI_INT, 0, MPI_COMM_WORLD);
// Root prints the gathered result
if (rank == 0) {
printf("Gathered data: ");
for (int i = 0; i < size; i++)
printf("%d ", send_data[i]);
printf("\n");
}
MPI_Finalize();
return 0;
}







Program 9: Write a MPI Program to demonstration of MPI_Reduce and MPI_Allreduce
(MPI_MAX, MPI_MIN, MPI_SUM, MPI_PROD)
#include <mpi.h>
#include <stdio.h>
int main(int argc, char** argv) {
int rank, size;
int value;
int sum, prod, max, min;
int sum_all, prod_all, max_all, min_all;
MPI_Init(&argc, &argv);
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Comm_size(MPI_COMM_WORLD, &size);
// Each process sets its own value (e.g., rank + 1)
value = rank + 1;
printf("Process %d has value %d\n", rank, value);
// ---------- MPI_Reduce ----------
MPI_Reduce(&value, &sum, 1, MPI_INT, MPI_SUM, 0, MPI_COMM_WORLD);
MPI_Reduce(&value, &prod, 1, MPI_INT, MPI_PROD, 0, MPI_COMM_WORLD);
MPI_Reduce(&value, &max, 1, MPI_INT, MPI_MAX, 0, MPI_COMM_WORLD);
MPI_Reduce(&value, &min, 1, MPI_INT, MPI_MIN, 0, MPI_COMM_WORLD);
if (rank == 0) {
printf("\n[Using MPI_Reduce at Root Process]\n");
printf("Sum = %d\n", sum);
printf("Prod = %d\n", prod);
printf("Max = %d\n", max);
printf("Min = %d\n", min);
}
// ---------- MPI_Allreduce ----------
MPI_Allreduce(&value, &sum_all, 1, MPI_INT, MPI_SUM, MPI_COMM_WORLD);
MPI_Allreduce(&value, &prod_all, 1, MPI_INT, MPI_PROD, MPI_COMM_WORLD);
MPI_Allreduce(&value, &max_all, 1, MPI_INT, MPI_MAX, MPI_COMM_WORLD);
MPI_Allreduce(&value, &min_all, 1, MPI_INT, MPI_MIN, MPI_COMM_WORLD);
printf("\n[Process %d] MPI_Allreduce Results:\n", rank);
printf(" Sum = %d\n", sum_all);
printf(" Prod = %d\n", prod_all);
printf(" Max = %d\n", max_all);
printf(" Min = %d\n", min_all);
MPI_Finalize();
return 0;
}
