#include <stdio.h>
#include <stdlib.h>
#include <string.h>
 typedef struct Appointment {
    int appointment_id;
    char patient_name[50];
    char doctor_name[50];
    char appt_time[20];
} Appointment;

typedef struct Node {
    Appointment data;
    struct Node *left;
    struct Node *right;
} Node;

Node *root = NULL;

Node* create_node(Appointment appt) {
    Node *new_node = (Node *)malloc(sizeof(Node));
    if (new_node == NULL) {
        printf("Memory allocation failed!\n");
        exit(EXIT_FAILURE);
    }
    new_node->data = appt;
    new_node->left = NULL;
    new_node->right = NULL;
    return new_node;
}

Node* insert_appointment(Node *node, Appointment appt) {
    if (node == NULL) {
        printf("\n? Appointment ID %d booked.\n", appt.appointment_id);
        return create_node(appt);
    }

    if (appt.appointment_id < node->data.appointment_id) {
        node->left = insert_appointment(node->left, appt);
    } else if (appt.appointment_id > node->data.appointment_id) {
        node->right = insert_appointment(node->right, appt);
    }
    return node;
}

Node* find_min(Node* node) {
    Node* current = node;
    while (current && current->left != NULL)
        current = current->left;
    return current;
}

Node* delete_appointment(Node *root, int id) {
    if (root == NULL) return root;

    if (id < root->data.appointment_id) {
        root->left = delete_appointment(root->left, id);
    } else if (id > root->data.appointment_id) {
        root->right = delete_appointment(root->right, id);
    } else {
       
        if (root->left == NULL) {
            Node *temp = root->right;
            free(root);
            return temp;
        } else if (root->right == NULL) {
            Node *temp = root->left;
            free(root);
            return temp;
        }

        
        Node* temp = find_min(root->right);
        root->data = temp->data;
        root->right = delete_appointment(root->right, temp->data.appointment_id);
    }
    return root;
}

Node* search_appointment(Node *root, int id) {
    if (root == NULL || root->data.appointment_id == id)
        return root;

    if (id > root->data.appointment_id)
        return search_appointment(root->right, id);
    return search_appointment(root->left, id);
}


void inorder_traversal(Node *root) {
    if (root != NULL) {
        inorder_traversal(root->left);
        printf("| %-15d | %-20s | %-18s | %-15s |\n",
               root->data.appointment_id,
               root->data.patient_name,
               root->data.doctor_name,
               root->data.appt_time);
        inorder_traversal(root->right);
    }
}


int main() {
    int choice = 0, search_id;
    Appointment new_appt;
    int id_base = 251023000;
    

    do {
        printf("\n===== Hospital Appointment System (BST) =====\n");
        printf("1. Book New Appointment\n");
        printf("2. Cancel Appointment (by ID)\n");
        printf("3. Search Appointment (by ID)\n");
        printf("4. Display Full Schedule\n");
        printf("5. Exit\n");
        printf("Enter your choice: ");
        
        if (scanf("%d", &choice) != 1) { 
            while (getchar() != '\n'); 
            choice = 0; 
        }

        switch (choice) {
            case 1: {
                static int serial = 1;
                new_appt.appointment_id = id_base + serial++;

                printf("Enter patient name: ");
                scanf("%s", new_appt.patient_name);

                printf("Enter doctor name: ");
                scanf("%s", new_appt.doctor_name);

                printf("Enter appointment time (YYYY-MM-DD_HH:MM): ");
                scanf("%s", new_appt.appt_time);

                root = insert_appointment(root, new_appt);
                break;
            }
            case 2: {
                printf("Enter Appointment ID to cancel: ");
                scanf("%d", &search_id);

                if (search_appointment(root, search_id)) {
                    root = delete_appointment(root, search_id);
                    printf("\n?? Appointment ID %d cancelled successfully.\n", search_id);
                } else {
                    printf("? Appointment ID %d not found.\n", search_id);
                }
                break;
            }
            case 3: {
                printf("Enter Appointment ID to search: ");
                scanf("%d", &search_id);
                Node *result = search_appointment(root, search_id);
                if (result) {
                    printf("\n--- Appointment Found ---\n");
                    printf("ID: %d\nPatient: %s\nDoctor: %s\nTime: %s\n",
                           result->data.appointment_id,
                           result->data.patient_name,
                           result->data.doctor_name,
                           result->data.appt_time);
                } else {
                    printf("? Appointment ID %d not found.\n", search_id);
                }
                break;
            }
            case 4:
                if (root == NULL) {
                    printf("\n?? Schedule is currently empty.\n");
                } else {
                    printf("\n--- Current Appointment Schedule (Sorted by ID) ---\n");
                    printf("| ID              | Patient Name         | Doctor Name        | Time           |\n");
                    printf("|-----------------|----------------------|--------------------|----------------|\n");
                    inorder_traversal(root);
                    printf("-----------------------------------------------------------------------------\n");
                }
                break;
            case 5:
                printf("\nSystem exiting. Goodbye!\n");
                break;
            default:
                printf("\n? Invalid choice. Please try again.\n");
        }

    } while (choice != 5);

    return 0;
}
