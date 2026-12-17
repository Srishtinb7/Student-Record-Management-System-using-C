# Student-Record-Management-System-using-C

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <errno.h>

#define MAX_STUDENTS 100
#define NAME_LENGTH 50
#define USN_LENGTH 20
#define DATA_FILE "students.dat"
#define SUBJECT_COUNT 3

typedef struct {
    char usn[USN_LENGTH];
    char name[NAME_LENGTH];
    float marks[SUBJECT_COUNT];
} Student;

Student students[MAX_STUDENTS];
int studentCount = 0;

int readLine(const char *prompt, char *buffer, size_t size) {
    printf("%s", prompt);

    if (fgets(buffer, (int)size, stdin) == NULL)
        return 0;

    size_t length = strlen(buffer);

    if (length > 0 && buffer[length - 1] == '\n')
        buffer[length - 1] = '\0';
    else {
        int ch;
        while ((ch = getchar()) != '\n' && ch != EOF);
    }

    return 1;
}

int readInt(const char *prompt, int min, int max, int *value) {
    char line[100];
    char *end;
    long number;

    while (1) {
        if (!readLine(prompt, line, sizeof(line)))
            return 0;

        errno = 0;
        number = strtol(line, &end, 10);

        if (line[0] != '\0' && *end == '\0' &&
            errno == 0 && number >= min && number <= max) {
            *value = (int)number;
            return 1;
        }

        printf("Invalid input. Enter a number from %d to %d.\n", min, max);
    }
}

int readMarks(const char *subject, float *marks) {
    char line[100];
    char *end;
    float value;

    while (1) {
        char prompt[100];

        snprintf(prompt, sizeof(prompt),
                 "Enter %s marks (0-100): ", subject);

        if (!readLine(prompt, line, sizeof(line)))
            return 0;

        errno = 0;
        value = strtof(line, &end);

        if (line[0] != '\0' && *end == '\0' &&
            errno == 0 && value >= 0 && value <= 100) {
            *marks = value;
            return 1;
        }

        printf("Invalid marks. Enter a value from 0 to 100.\n");
    }
}

int findStudentIndex(const char *usn) {
    for (int i = 0; i < studentCount; i++) {
        if (strcmp(students[i].usn, usn) == 0)
            return i;
    }
    return -1;
}

int saveRecords(void) {
    FILE *file = fopen(DATA_FILE, "wb");

    if (file == NULL) {
        printf("Error saving records.\n");
        return 0;
    }

    if (fwrite(&studentCount, sizeof(studentCount), 1, file) != 1 ||
        (studentCount > 0 &&
         fwrite(students, sizeof(Student),
                studentCount, file) != (size_t)studentCount)) {
        printf("Error writing records.\n");
        fclose(file);
        return 0;
    }

    fclose(file);
    return 1;
}

void loadRecords(void) {
    FILE *file = fopen(DATA_FILE, "rb");

    if (file == NULL)
        return;

    int count = 0;

    if (fread(&count, sizeof(count), 1, file) == 1 &&
        count >= 0 && count <= MAX_STUDENTS) {

        if (count == 0 ||
            fread(students, sizeof(Student),
                  count, file) == (size_t)count) {
            studentCount = count;
        }
    }

    fclose(file);
}

float calculateTotal(Student student) {
    float total = 0;

    for (int i = 0; i < SUBJECT_COUNT; i++)
        total += student.marks[i];

    return total;
}

float calculateAverage(Student student) {
    return calculateTotal(student) / SUBJECT_COUNT;
}

const char *calculateGrade(float average) {
    if (average >= 90) return "A+";
    if (average >= 80) return "A";
    if (average >= 70) return "B";
    if (average >= 60) return "C";
    if (average >= 50) return "D";
    return "F";
}

void printStudent(Student student) {
    printf("\n---------------------------------------------\n");
    printf("USN       : %s\n", student.usn);
    printf("Name      : %s\n", student.name);
    printf("Subject 1 : %.2f\n", student.marks[0]);
    printf("Subject 2 : %.2f\n", student.marks[1]);
    printf("Subject 3 : %.2f\n", student.marks[2]);
    printf("Total     : %.2f / 300\n", calculateTotal(student));
    printf("Average   : %.2f\n", calculateAverage(student));
    printf("Grade     : %s\n",
           calculateGrade(calculateAverage(student)));
    printf("---------------------------------------------\n");
}

int enterStudentDetails(Student *student) {
    if (!readLine("Enter USN: ", student->usn,
                  sizeof(student->usn)))
        return 0;

    if (student->usn[0] == '\0') {
        printf("USN cannot be empty.\n");
        return 0;
    }

    if (!readLine("Enter student name: ", student->name,
                  sizeof(student->name)))
        return 0;

    if (student->name[0] == '\0') {
        printf("Name cannot be empty.\n");
        return 0;
    }

    for (int i = 0; i < SUBJECT_COUNT; i++) {
        char subject[20];
        snprintf(subject, sizeof(subject), "Subject %d", i + 1);

        if (!readMarks(subject, &student->marks[i]))
            return 0;
    }

    return 1;
}

void addStudent(void) {
    if (studentCount >= MAX_STUDENTS) {
        printf("Record limit reached.\n");
        return;
    }

    Student newStudent;

    printf("\n--- Add Student ---\n");

    if (!enterStudentDetails(&newStudent))
        return;

    if (findStudentIndex(newStudent.usn) != -1) {
        printf("USN already exists.\n");
        return;
    }

    students[studentCount++] = newStudent;

    if (saveRecords())
        printf("Student record added successfully!\n");
}

void displayAllStudents(void) {
    if (studentCount == 0) {
        printf("No student records found.\n");
        return;
    }

    printf("\n================ STUDENT RECORDS ================\n");

    printf("%-15s %-22s %8s %8s %8s %8s\n",
           "USN", "NAME", "SUB 1", "SUB 2", "SUB 3", "AVERAGE");

    for (int i = 0; i < studentCount; i++) {
        printf("%-15s %-22.22s %8.2f %8.2f %8.2f %8.2f\n",
               students[i].usn,
               students[i].name,
               students[i].marks[0],
               students[i].marks[1],
               students[i].marks[2],
               calculateAverage(students[i]));
    }

    printf("Total records: %d\n", studentCount);
}

void searchStudent(void) {
    char usn[USN_LENGTH];

    printf("\n--- Search Student ---\n");

    if (!readLine("Enter USN to search: ", usn, sizeof(usn)))
        return;

    int index = findStudentIndex(usn);

    if (index == -1)
        printf("Student record not found.\n");
    else {
        printf("Student record found:\n");
        printStudent(students[index]);
    }
}

void updateStudent(void) {
    char usn[USN_LENGTH];

    printf("\n--- Update Student ---\n");

    if (!readLine("Enter USN to update: ", usn, sizeof(usn)))
        return;

    int index = findStudentIndex(usn);

    if (index == -1) {
        printf("Student record not found.\n");
        return;
    }

    Student updated = students[index];

    if (!readLine("Enter new name: ", updated.name,
                  sizeof(updated.name)))
        return;

    if (updated.name[0] == '\0') {
        printf("Name cannot be empty.\n");
        return;
    }

    for (int i = 0; i < SUBJECT_COUNT; i++) {
        char subject[20];
        snprintf(subject, sizeof(subject), "Subject %d", i + 1);

        if (!readMarks(subject, &updated.marks[i]))
            return;
    }

    students[index] = updated;

    if (saveRecords())
        printf("Student record updated successfully!\n");
}

void deleteStudent(void) {
    char usn[USN_LENGTH];

    printf("\n--- Delete Student ---\n");

    if (!readLine("Enter USN to delete: ", usn, sizeof(usn)))
        return;

    int index = findStudentIndex(usn);

    if (index == -1) {
        printf("Student record not found.\n");
        return;
    }

    for (int i = index; i < studentCount - 1; i++)
        students[i] = students[i + 1];

    studentCount--;

    if (saveRecords())
        printf("Student record deleted successfully!\n");
}

void showMenu(void) {
    printf("\n===============================================\n");
    printf("       STUDENT RECORD MANAGEMENT SYSTEM\n");
    printf("===============================================\n");
    printf("1. Add Student\n");
    printf("2. Display All Students\n");
    printf("3. Search Student\n");
    printf("4. Update Student\n");
    printf("5. Delete Student\n");
    printf("6. Exit\n");
    printf("===============================================\n");
}

int main(void) {
    int choice;

    loadRecords();

    printf("Welcome to Student Record Management System!\n");
    printf("Loaded %d saved record(s).\n", studentCount);

    while (1) {
        showMenu();

        if (!readInt("Enter your choice (1-6): ",
                     1, 6, &choice)) {
            printf("Input ended. Exiting program.\n");
            break;
        }

        switch (choice) {
            case 1:
                addStudent();
                break;

            case 2:
                displayAllStudents();
                break;

            case 3:
                searchStudent();
                break;

            case 4:
                updateStudent();
                break;

            case 5:
                deleteStudent();
                break;

            case 6:
                printf("Thank you for using the system. Goodbye!\n");
                return 0;
        }
    }

    return 0;
}

##sample output 
1. Add Student
2. Display All Students
3. Search Student
4. Update Student
5. Delete Student
6. Exit
   USN       : 1BG24CS001
Name      : Ananya Rao
Total     : 263.00 / 300
Average   : 87.67
Grade     : A
