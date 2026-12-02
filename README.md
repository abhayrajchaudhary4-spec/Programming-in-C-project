#include <stdio.h>

int main()
{
    int slots = 10;
    int parked = 0;
    int choice;

    do
    {
        printf("\n==============================\n");
        printf("   PARKING SLOT MANAGEMENT\n");
        printf(" ===============================\n");

        printf("1. Park Vehicle\n");
        printf("2. Remove Vehicle\n");
        printf("3. Available Slots\n");
        printf("4. Exit\n");

        printf("\nEnter Your Choice: ");
        scanf("%d", &choice);

        switch(choice)
        {
            case 1:
                if(parked < slots)
                {
                    parked++;
                    printf("\nVehicle Parked Successfully!\n");
                }
                else
                {
                    printf("\nParking Full!\n");
                }
                break;

            case 2:
                if(parked > 0)
                {
                    parked--;
                    printf("\nVehicle Removed Successfully!\n");
                }
                else
                {
                    printf("\nParking Already Empty!\n");
                }
                break;

            case 3:
                printf("\nTotal Slots: %d\n", slots);
                printf("Parked Vehicles: %d\n", parked);
                printf("Available Slots: %d\n", slots - parked);
                break;

            case 4:
                printf("\nThank You for Using Parking System!\n");
                break;

            default:
                printf("\nInvalid Choice! Try Again.\n");
        }

    } while(choice != 4);

    return 0;
}