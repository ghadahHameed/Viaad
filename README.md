# Viaad

**A C# Windows Forms savings planner that turns your salary and goals into a clear saving plan.**

[العربية](README.ar.md)

Viaad (فياض) helps you plan your savings without manual calculations. Tell it how much of your salary you want to save, or the price of something you want to buy, and it calculates instantly how much you will save and how long it will take to reach your goal.

The name comes from the Arabic word *Fayyad*, an intensive form of "to overflow", meaning abundant. It reflects the money you build up by saving.

---

## The Problem

- **Manual calculations are slow and error-prone**: working out savings by hand wastes time and leads to inaccurate results.
- **Financial formulas are hard for many people**: not everyone knows how to turn a goal into a monthly plan.
- **Goals without a timeline are hard to reach**: people often don't know how long it will take to afford what they want.

## The Solution

Viaad applies the formulas automatically from the user's input and shows the result right away, giving a clear picture of what to save and when the goal will be reached.

---

## Features

### Welcome Page
- The app opens on a starting page that leads to either planner.
- Every page links to the others, and each move closes the previous window so pages never pile up.

### Saving Page
- Enter your **salary**, the **percentage** you want to save, and the **number of months**.
- Viaad calculates the **amount saved per month** and the **total saved** over the whole period.

### Goods Page
- Enter the **price of a product** and the **amount you can save each month**.
- Viaad calculates how many **months** it will take to buy it, also shown as **years and remaining months**.

### Input Validation
- Only positive numeric values are accepted.
- Wrong formats and out-of-range numbers are caught and explained in a clear message instead of crashing the app.
- A **Clear all** button resets every field on each page.

---

## Tech Stack

| | |
|---|---|
| **Language** | C# |
| **Framework** | .NET 6 (`net6.0-windows`) |
| **UI** | Windows Forms, three forms with navigation between them |
| **Tools** | Visual Studio |
