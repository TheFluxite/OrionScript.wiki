# `let` Keyword
Not to be mistaken with [const](https://github.com/TheFluxite/OrionScript/wiki/const)

The `let` keyword is used to **declare mutable variables** in OrionScript.

Variables declared with `let` can have their values changed after they are created.

---

## 📌 Syntax

```orion
let variableName = value
```

---

## ✅ Example

```orion
let x = 45
```

In this example:

* A variable named `x` is created
* The value `45` is assigned to `x`
* The value of `x` can be changed later in the program

---

## 🔄 Reassigning Values

```orion
let x = 45
x = 100
```

---

## 📝 Notes

* `let` creates **mutable** variables
* Use `const` if the value should not change
* Variables declared with `let` exist in the current scope