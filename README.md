#include <stdio.h>

int main() {
    int arr[] = {1, 2, 3, 4, 5};
    int n = sizeof(arr) / sizeof(arr[0]);
    int is_sorted = 1; // assume sorted

    for (int i = 0; i < n - 1; i++) {
        if (arr[i] > arr[i + 1]) {
            is_sorted = 0;
            break;
        }
    }

    if (is_sorted)
        printf("Array is sorted.\n");
    else
        printf("Array is not sorted.\n");

    return 0;
}
OUTPUT
Array is sorted.
PYTHON
arr = [1, 2, 3, 4, 5]

is_sorted = True

for i in range(len(arr) - 1):
    if arr[i] > arr[i + 1]:
        is_sorted = False
        break

if is_sorted:
    print("Array is sorted.")
else:
    print("Array is not sorted.")
OUTPUT
Array is sorted.
# Check-if-array-is-sorted
