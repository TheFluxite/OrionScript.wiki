# `const` Keyword
Not to be mistaken with [let](https://github.com/TheFluxite/OrionScript/wiki/let)

The `const` keyword is used to **declare immutable variables** in OrionScript.

Variables declared with `const` **cannot be changed** after they are created.

---

## 📌 Syntax

```orion
const variableName = value
```

---

## ✅ Example

```orion
const x = 45
```

In this example:

* A constant named `x` is created
* The value `45` is assigned to `x`
* The value of `x` **cannot** be changed later

---

## ❌ Reassigning Values (Not Allowed)

```orion
const x = 45
x = 100 // Error
```

---

## 📝 Notes

* `const` creates **immutable** variables
* The value must be assigned at declaration
* Use `let` if the value needs to change
* Constants exist in the current scope