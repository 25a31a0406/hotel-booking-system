#include <stdio.h>
#include <string.h>

#define MAX_ROOMS 50

typedef struct {
    int roomNumber;
    int isBooked;
    char customerName[50];
} Room;

Room rooms[MAX_ROOMS];
int totalRooms = 0;

/* Load data from file */
void loadData() {
    FILE *fp = fopen("hotel.dat", "rb");
    if (fp == NULL) {
        return;
    }
    fread(&totalRooms, sizeof(int), 1, fp);
    fread(rooms, sizeof(Room), totalRooms, fp);
    fclose(fp);
}

/* Save data to file */
void saveData() {
    FILE *fp = fopen("hotel.dat", "wb");
    fwrite(&totalRooms, sizeof(int), 1, fp);
    fwrite(rooms, sizeof(Room), totalRooms, fp);
    fclose(fp);
}

/* Add rooms */
void addRooms() {
    int n;
    printf("Enter number of rooms to add: ");
    scanf("%d", &n);

    for (int i = 0; i < n; i++) {
        rooms[totalRooms].roomNumber = totalRooms + 1;
        rooms[totalRooms].isBooked = 0;
        strcpy(rooms[totalRooms].customerName, "None");
        totalRooms++;
    }

    printf("%d rooms added successfully!\n", n);
}

/* Display rooms */
void viewRooms() {
    printf("\nRoom Details:\n");
    printf("Room No\tStatus\t\tCustomer\n");

    for (int i = 0; i < totalRooms; i++) {
        printf("%d\t%s\t\t%s\n",
               rooms[i].roomNumber,
               rooms[i].isBooked ? "Booked" : "Available",
               rooms[i].customerName);
    }
}

/* Book a room */
void bookRoom() {
    int roomNo;
    char name[50];

    printf("Enter room number to book: ");
    scanf("%d", &roomNo);

    if (roomNo < 1 || roomNo > totalRooms) {
        printf("Invalid room number!\n");
        return;
    }

    if (rooms[roomNo - 1].isBooked) {
        printf("Room already booked!\n");
        return;
    }

    printf("Enter customer name: ");
    scanf("%s", name);

    rooms[roomNo - 1].isBooked = 1;
    strcpy(rooms[roomNo - 1].customerName, name);

    printf("Room booked successfully!\n");
}

/* Checkout */
void checkoutRoom() {
    int roomNo;

    printf("Enter room number to checkout: ");
    scanf("%d", &roomNo);

    if (roomNo < 1 || roomNo > totalRooms) {
        printf("Invalid room number!\n");
        return;
    }

    if (!rooms[roomNo - 1].isBooked) {
        printf("Room is already free!\n");
        return;
    }

    rooms[roomNo - 1].isBooked = 0;
    strcpy(rooms[roomNo - 1].customerName, "None");

    printf("Checkout successful!\n");
}

/* Menu */
int main() {
    int choice;

    loadData();

    while (1) {
        printf("\n===== HOTEL MENU =====\n");
        printf("1. Add Rooms\n");
        printf("2. View Rooms\n");
        printf("3. Book Room\n");
        printf("4. Checkout Room\n");
        printf("5. Save & Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1: addRooms(); break;
            case 2: viewRooms(); break;
            case 3: bookRoom(); break;
            case 4: checkoutRoom(); break;
            case 5:
                saveData();
                printf("Data saved. Exiting...\n");
                return 0;
            default:
                printf("Invalid choice!\n");
        }
    }
}