# MemoryManagmentInC
This code is an example of my memory management skills with the C programing language.


This code explores **how C interacts with memory** through type casting, pointers, dynamic allocation, and 2D arrays. 
It builds practical intuition for memory layouts, pointer arithmetic, and matrix operations.

---

## 📂 Files

* **MemCast.c** — investigates memory casting, showing how integer arrays can be reinterpreted as character arrays.
* **Array2D.c** — dynamically allocates and manipulates 2D arrays, prints initialization and diagonal matrices.
* **MatrixMult.c** — performs matrix multiplication on dynamically allocated 2D arrays.

---

## 🧪 Key Concepts

1. **Type Casting & Memory Layout (MemCast.c)**

   * Observe how a block of memory can be accessed as different types (`int*` vs. `char*`).
   * Explore addresses, hex values, and how casting changes interpretation.

2. **Dynamic 2D Arrays (Array2D.c)**

   * Use `malloc` to allocate an `n × n` matrix as an array of row pointers.
   * Initialize with zeros, then transform into a diagonal matrix.
   * Practice printing with pointer notation (no `[]`).

3. **Matrix Multiplication (MatrixMult.c)**

   * Implement `matMult` to multiply two square matrices.
   * Demonstrate row-by-column summation with nested loops.
   * Print input and output matrices for verification.

---

## 🚀 Build & Run

Compile each file individually using GCC:

```bash
# Memory casting demo
gcc MemCast.c -o memcast && ./memcast

# 2D array allocation + diagonal
gcc Array2D.c -o array2d && ./array2d

# Matrix multiplication
gcc MatrixMult.c -o matrixmult && ./matrixmult
```

---

## 📝 Sample Outputs

### MemCast.c

```
Initial value of four_ints[0]: 2
Modified value of four_ints[0]: 44434241
Value of four_ints[1]: 2
Address of four_ints[0]: 0x7ffc..., Value: 44434241
...
```

### Array2D.c (n=5)

```
0 0 0 0 0
0 0 0 0 0
0 0 0 0 0
0 0 0 0 0
0 0 0 0 0

1 0 0 0 0
0 2 0 0 0
0 0 3 0 0
0 0 0 4 0
0 0 0 0 5
```

### MatrixMult.c (n=3)

```
Matrix A:
0 1 2
1 2 3
2 3 4

Matrix B:
1 0 0
0 1 0
0 0 1

Resulting Matrix C (A * B):
0 1 2
1 2 3
2 3 4
```

---

## ⚠️ Notes

* All code avoids array indexing syntax (`[]`) in key logic; pointer arithmetic is required.
* Always free dynamically allocated memory with `free()` to avoid leaks.

---

implemented memory casting, dynamic 2D arrays, and matrix multiplication in C using pointer arithmetic and malloc/free discipline.

---

## 📄 License

MIT — educational use encouraged.
