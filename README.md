# Solid Rhombus Pattern

A program that prints a solid rhombus (parallelogram) shape made of `*` characters using nested loops.

---

## What It Does

Prints a filled rhombus pattern to the console. Each row is offset by leading spaces and filled with stars, creating a slanted diamond/parallelogram shape.

**Example Output (rows = 5, cols = 8):**

```
        * * * * * * * *
      * * * * * * * * *
    * * * * * * * * * *
  * * * * * * * * * * *
* * * * * * * * * * * *
```

---

## How It Works

The pattern uses two nested loops:

- **Outer loop** — iterates over each row
- **Inner loop 1** — prints leading spaces to create the slant
- **Inner loop 2** — prints the `*` characters to fill the row

### Logic

| Row (i) | Leading Spaces | Stars Printed |
|---------|---------------|---------------|
| 1       | n - 1         | cols          |
| 2       | n - 2         | cols          |
| ...     | ...           | ...           |
| n       | 0             | cols          |

Where `n` = number of rows and `cols` = number of columns.

---

## Code Examples

### Python

```python
def solid_rhombus(rows, cols):
    for i in range(1, rows + 1):
        # Print leading spaces
        print(" " * (rows - i), end="")
        # Print stars
        print("* " * cols)

# Example usage
solid_rhombus(5, 8)
```

### C

```c
#include <stdio.h>

void solidRhombus(int rows, int cols) {
    for (int i = 1; i <= rows; i++) {
        // Print leading spaces
        for (int j = 1; j <= rows - i; j++) {
            printf(" ");
        }
        // Print stars
        for (int k = 1; k <= cols; k++) {
            printf("* ");
        }
        printf("\n");
    }
}

int main() {
    solidRhombus(5, 8);
    return 0;
}
```

### Java

```java
public class SolidRhombus {
    public static void solidRhombus(int rows, int cols) {
        for (int i = 1; i <= rows; i++) {
            // Print leading spaces
            for (int j = 1; j <= rows - i; j++) {
                System.out.print(" ");
            }
            // Print stars
            for (int k = 1; k <= cols; k++) {
                System.out.print("* ");
            }
            System.out.println();
        }
    }

    public static void main(String[] args) {
        solidRhombus(5, 8);
    }
}
```

---

## Parameters

| Parameter | Description              | Example |
|-----------|--------------------------|---------|
| `rows`    | Number of rows (height)  | `5`     |
| `cols`    | Number of columns (width)| `8`     |

---

## Key Concepts

- **Nested loops** — one loop for rows, inner loops for spaces and stars
- **Offset pattern** — leading spaces decrease by 1 each row, creating the slant
- **Solid fill** — every position within each row is filled with a star (unlike hollow patterns)

---

## Variations

| Variation         | Description                                      |
|------------------|--------------------------------------------------|
| Hollow rhombus    | Only the border is printed; inside is empty      |
| Right-slanted     | Spaces increase instead of decrease (mirror)     |
| Custom character  | Replace `*` with any character (e.g., `#`, `@`) |

---

## Complexity

| Metric | Value        |
|--------|--------------|
| Time   | O(rows × cols) |
| Space  | O(1)         |