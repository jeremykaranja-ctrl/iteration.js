// iteration.js

// =====================
// ARRAY ITERATION
// =====================

const fruits = ["apple", "banana", "mango", "orange"];

// 1. for loop
console.log("Using for loop:");
for (let i = 0; i < fruits.length; i++) {
  console.log(fruits[i]);
}

// 2. for...of loop
console.log("\nUsing for...of:");
for (const fruit of fruits) {
  console.log(fruit);
}

// 3. forEach method
console.log("\nUsing forEach:");
fruits.forEach((fruit, index) => {
  console.log(`${index}: ${fruit}`);
});

// 4. map (creates new array)
console.log("\nUsing map:");
const upperFruits = fruits.map(fruit => fruit.toUpperCase());
console.log(upperFruits);


// =====================
// OBJECT ITERATION
// =====================

const person = {
  name: "John",
  age: 30,
  city: "New York"
};

// 1. for...in loop
console.log("\nUsing for...in:");
for (const key in person) {
  console.log(`${key}: ${person[key]}`);
}

// 2. Object.keys()
console.log("\nUsing Object.keys():");
Object.keys(person).forEach(key => {
  console.log(`${key}: ${person[key]}`);
});

// 3. Object.values()
console.log("\nUsing Object.values():");
Object.values(person).forEach(value => {
  console.log(value);
});

// 4. Object.entries()
console.log("\nUsing Object.entries():");
Object.entries(person).forEach(([key, value]) => {
  console.log(`${key}: ${value}`);
});


// =====================
// NESTED EXAMPLE
// =====================

const users = [
  { name: "Alice", age: 25 },
  { name: "Bob", age: 28 }
];

console.log("\nIterating nested array of objects:");
users.forEach(user => {
  Object.entries(user).forEach(([key, value]) => {
    console.log(`${key}: ${value}`);
  });
  console.log("---");
});
